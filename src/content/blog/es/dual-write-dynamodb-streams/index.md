---
title: 'Reintentar no te va a salvar: el problema del dual write en AWS'
summary: 'Un dual write es guardar en la base y publicar un evento como si fueran una sola operación. No lo son: si tu Lambda muere en el medio, la plata se movió y nadie se enteró. Por qué el dual write no se arregla con reintentos ni con transacciones, y cómo eliminarlo en AWS con DynamoDB Streams, un outbox y una Lambda, con los límites que trae.'
date: '2026-12-29'
draft: false
tags:
  - AWS
  - DynamoDB
  - Serverless
  - SystemDesign
  - DistributedSystems
---

## Contenido
- [La escena](#la-escena)
- [Qué es el dual write](#qué-es-el-dual-write)
- [Los arreglos que no arreglan nada](#los-arreglos-que-no-arreglan-nada)
- [La idea: escribir una sola vez](#la-idea-escribir-una-sola-vez)
- [Dos variantes: stream directo u outbox](#dos-variantes-stream-directo-u-outbox)
- [La Lambda que publica](#la-lambda-que-publica)
- [Qué pasa cuando falla](#qué-pasa-cuando-falla)
- [Lo que esto no resuelve](#lo-que-esto-no-resuelve)
- [Ventajas y desventajas](#ventajas-y-desventajas)
- [Qué monitorear](#qué-monitorear)
- [Cuándo usar otra cosa](#cuándo-usar-otra-cosa)
- [Checklist](#checklist)
- [Conclusión](#conclusión)

## La escena
Ana abre su billetera virtual y le transfiere $50.000 a Juan. Del otro lado, una Lambda hace dos cosas:

1. Guarda la transferencia en DynamoDB.
2. Publica un evento `TransferCompleted` en SNS.

De ese evento dependen tres servicios: el que le avisa a Juan que recibió plata, el de antifraude y el que le manda el comprobante a Ana.

Un día, la Lambda llega a su timeout justo después del paso 1. La plata se movió, pero el evento nunca salió. Juan no se entera, Ana no tiene comprobante y antifraude nunca vio el movimiento. Tampoco hay un error claro: en la base, la transferencia está perfecta.

## Qué es el dual write
Hay **dual write** cada vez que una operación escribe en dos sistemas distintos que no comparten una transacción. Como pueden fallar por separado, hay cuatro finales posibles:

![Los cuatro finales posibles de un dual write entre DynamoDB y SNS: todo bien, evento perdido, evento fantasma o timeout ambiguo](/photos/dynamo-dual-write.svg)

El problema no está en ninguna de las dos líneas, sino en el hueco que hay entre ellas. Por eso no se arregla escribiendo mejor el código.

## Los arreglos que no arreglan nada
**Publicar primero y guardar después.** Si DynamoDB rechaza la escritura, a Juan le llega un aviso por plata que nunca recibió. Es peor que antes.

**Reintentar.** Sirve si SNS tuvo un error pasajero. Si lo que murió es la Lambda, los reintentos de tu código murieron con ella.

AWS puede volver a ejecutarla: si la invocación fue asíncrona, [lo intenta dos veces más por defecto](https://docs.aws.amazon.com/lambda/latest/dg/invocation-async-error-handling.html). Pero ese nuevo intento arranca de cero y se encuentra con la transferencia ya guardada. Si no lo contemplaste, la duplica. Si la saltea por repetida, saltea también el evento. Para que reintentar funcione, algo tiene que recordar qué quedó pendiente.

**Usar una transacción de DynamoDB.** Es atómica de verdad, pero solo entre ítems de DynamoDB. SNS no participa, así que el hueco sigue en el mismo lugar.

Los dos primeros intentan coordinar dos sistemas. El tercero no alcanza por sí solo, pero da una pista: dentro de DynamoDB sí hay atomicidad.

## La idea: escribir una sola vez
Si no podés escribir en dos sistemas de forma atómica, **escribí en uno solo y dejá que el segundo se entere por el primero**.

DynamoDB ya trae la pieza que hace falta. [DynamoDB Streams](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.html) es un registro ordenado de los cambios de una tabla, que se conserva durante 24 horas. Tu servicio guarda y termina. Después, una Lambda conectada al stream recibe el cambio y lo publica. El stream es justamente eso que faltaba: algo que recuerda lo pendiente aunque el proceso muera.

![El servicio escribe solo en DynamoDB, el stream registra el cambio y una Lambda lo publica en SNS, que lo reparte a tres colas SQS](/photos/dynamo-streams-architecture.svg)

Así quedan los finales de antes:

- **Evento perdido:** si la Lambda que publica se cae, el registro sigue en el stream y se reintenta. Tenés 24 horas de margen, que no es lo mismo que "para siempre".
- **Evento fantasma:** si la escritura falla, no hay registro y no hay nada que publicar.
- **Timeout ambiguo:** ante la duda, se publica de nuevo. El duplicado se resuelve en el consumidor.

SNS y SQS cumplen otra función. DynamoDB recomienda no tener más de dos lectores por shard (cada una de las partes en que se divide el stream), así que colgar una Lambda por cada servicio interesado no escala. Con un solo lector que publica en SNS, sumar un consumidor es sumar una cola.

## Dos variantes: stream directo u outbox
Falta decidir **sobre qué tabla** ponés el stream.

![Comparación entre el stream directo sobre la tabla de transferencias y el ítem outbox guardado en la misma transacción](/photos/dynamo-direct-vs-outbox.svg)

### Stream directo
El stream está en la tabla de negocio. La Lambda recibe el ítem antes y después del cambio, y deduce qué pasó: si la transferencia pasó de pendiente a completada, entonces es un `TransferCompleted`.

Es lo más simple, porque no agrega ninguna escritura. El costo aparece con el tiempo: la lógica que traduce cambios en eventos depende de tu esquema. Si alguien renombra un campo o corrige datos con un script, puede romper eventos o disparar algunos que no corresponden.

### Ítem outbox
El evento se guarda ya armado en una tabla `outbox`, en la **misma transacción** que los datos. El stream está en esa tabla, y la Lambda no deduce nada: publica lo que encuentra.

Es la misma transacción que descartamos antes, usada donde sí sirve: el saldo de Ana, el de Juan, la transferencia y el evento se guardan todos o no se guarda ninguno.

El evento pasa a ser un contrato explícito: podés cambiar cómo guardás las transferencias sin romperle nada a nadie. Y como queda en la tabla hasta que lo borra el TTL (la fecha de vencimiento que DynamoDB permite ponerle a cada ítem), podés volver a publicarlo aunque el stream ya lo haya olvidado.

### Cuál elegir

| | Stream directo | Ítem outbox |
|---|---|---|
| **Escrituras** | Ninguna extra | Un ítem más por evento, que DynamoDB escribe dos veces por ser transaccional |
| **Contrato** | Atado al esquema de la tabla | Separado del esquema |
| **Qué pasó** | Hay que deducirlo del antes y el después | Lo dice el evento |
| **Orden** | Garantizado para cada transferencia | No garantizado entre eventos de una misma transferencia |
| **Reprocesar** | Hasta 24 horas | Hasta que venza el TTL |

La fila del orden suele sorprender. DynamoDB Streams garantiza el orden **por ítem**. Con stream directo, todos los cambios de una transferencia ocurren sobre el mismo ítem. Con outbox, `TransferCreated` y `TransferCompleted` son dos ítems distintos, y nada asegura que salgan en ese orden.

Mi recomendación: **stream directo** si el evento es simple y el mismo equipo maneja los dos lados. **Outbox** si el evento lo consumen otros equipos o necesitás poder reprocesar.

## La Lambda que publica
Su trabajo es chico: recibe un grupo de cambios, publica cada evento en SNS y avisa cuáles no pudo publicar. Ese último paso es el que se suele olvidar, y ahí hay dos trampas.

**Trampa 1: una respuesta exitosa puede esconder fallos.** Cuando publicás varios mensajes juntos, SNS [puede aceptar ocho, rechazar dos y responder 200 igual](https://docs.aws.amazon.com/sns/latest/api/API_PublishBatch.html). Si la Lambda no revisa mensaje por mensaje, termina bien, el stream avanza y esos dos eventos se pierden. Es el mismo problema que querías resolver, un paso más adelante.

**Trampa 2: reintentar un registro es reintentar los que siguen.** Por defecto, si algo falla se repite el grupo entero. Si activás el reporte de fallos parciales, Lambda retoma desde el primer fallo. Aun así, si falló el tercero de diez, del cuarto en adelante se publican otra vez, aunque ya hubieran salido.

## Qué pasa cuando falla
Un shard se lee en orden. Si un registro no se puede publicar, los que vienen detrás esperan. Y con la configuración por defecto, Lambda reintenta hasta que el registro vence. La [documentación](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html) lo dice sin vueltas: un registro malo puede bloquear el shard hasta un día.

![Con la configuración por defecto, un registro que falla traba el shard hasta 24 horas; con límites, se aparta a S3 y el resto sigue](/photos/dynamo-streams-failure.svg)

La solución no está en el código, sino en cómo conectás el stream con la Lambda. Son cuatro decisiones:

- **Ponerles un límite a los reintentos**, por cantidad y por antigüedad. Es una decisión de compromiso: con pocos, una caída corta de SNS descarta eventos sanos. Con demasiados, un registro roto frena a todos.
- **Aislar al culpable.** Lambda puede partir el grupo en dos cada vez que falla, hasta que el registro roto queda solo y el resto sigue.
- **Guardar lo que se descarta.** Lambda puede mandar los fallos a otro lugar. Si es una cola SQS o un topic SNS, recibís solo los metadatos, no el evento. S3 guarda también el registro completo.
- **Filtrar lo que no es un evento nuevo.** Cuando el TTL borra un evento viejo de la outbox, ese borrado también aparece en el stream.

Un detalle más: el TTL borra por fecha, no porque el evento se haya publicado. Que sea bastante más largo que lo que tardás en descubrir y corregir un problema.

## Lo que esto no resuelve
**Los duplicados.** El procesamiento es **at-least-once**: mientras el registro no venza ni se descarte, el evento sale, pero puede salir más de una vez. Cada consumidor tiene que ser idempotente, por ejemplo guardando el id de los eventos que ya procesó. SNS FIFO ayuda, pero deduplica solo dentro de una ventana de cinco minutos, y un reintento puede llegar horas después. Lo desarrollé en [Idempotencia: cómo diseñar sistemas que sobreviven a los reintentos](/blog/que-es-la-idempotencia) y lo puse a prueba en [Idempotencia en la práctica](/blog/idempotencia-en-la-practica).

**El orden de punta a punta.** Aunque el stream entregue en orden, con SNS y SQS estándar los mensajes pueden llegar desordenados. Las versiones FIFO conservan el orden en que publicaste dentro de cada grupo de mensajes, pero no corrigen uno que ya venía mal, como puede pasar con el outbox. Lo más robusto es incluir un **número de versión** de la transferencia en el evento, para que el consumidor detecte lo que llega tarde y decida si lo aplica o lo ignora.

**La transacción vista desde afuera.** Lo que guardaste junto no llega junto. Los registros de una misma transacción pueden aparecer en el stream en momentos distintos, mezclados con otros. Si un consumidor necesita todos los datos, ponelos en un solo evento.

## Ventajas y desventajas
**A favor**

- **No hay un relay propio que mantener.** Nadie consulta una tabla cada 100 ms ni coordina instancias: Lambda lee el stream por vos.
- **Leer el stream desde Lambda no tiene costo.** Pagás las invocaciones, no las lecturas.
- **Tu servicio depende de menos cosas.** Si SNS se cae, las transferencias se siguen guardando.

**En contra**

- **Las 24 horas son un límite duro.** Un problema que empieza el viernes a la noche y se descubre el lunes ya perdió registros del stream.
- **Solo dos lectores por shard**, y uno recomendado si usás tablas globales.
- **Es asíncrono.** El evento sale después de responderle al usuario. Si algo necesita estar listo en la misma respuesta, no va por acá.
- **Hay más piezas para depurar.** Un evento que no llegó puede haberse frenado en el stream, la Lambda, SNS o la cola.
- **Te ata a AWS.** El patrón es portable; esta implementación, no.

## Qué monitorear
La métrica principal es `IteratorAge`: cuánto tiempo pasó entre que el registro entró al stream y que llegó a tu Lambda. Si crece, te estás atrasando, aunque no haya ningún error. Poné la alarma en minutos, no en horas: cuando se acerca a 24, estás por perder eventos.

La segunda alarma es sobre el **destino de fallos**. Cada objeto en ese bucket es un evento que nadie recibió. Si nadie lo mira, volviste a perder eventos en silencio, solo que con un respaldo.

## Cuándo usar otra cosa
- **EventBridge Pipes**, si la Lambda solo mueve datos de un lado al otro. Conecta el stream con el destino con menos código propio.
- **Kinesis Data Streams para DynamoDB**, si 24 horas o dos lectores te quedan cortos. Retiene hasta un año y admite más consumidores, pero los registros pueden llegar duplicados o desordenados.
- **Nada de esto**, si perder un evento cada tanto no le importa a nadie. Para una métrica de uso, publicar directo está bien.

Y si lo que tenés es un proceso largo entre varios servicios, con pasos que se pueden deshacer, este patrón es una pieza de algo más grande: el [patrón Saga](/blog/saga-pattern-orquestacion).

**Un caso real:** Zalando, una de las tiendas de moda online más grandes de Europa, usa stream directo en su servicio de pagos: una Lambda compara el antes y el después, publica el cambio y manda a SQS lo que no pudo salir. A cambio, aceptan no garantizar el orden.

**Para leer más:** [Zalando: publicar eventos con DynamoDB y Lambda](https://engineering.zalando.com/posts/2022/02/transactional-outbox-with-aws-lambda-and-dynamodb.html) · [AWS: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

## Checklist
1. **¿Tu servicio escribe en un solo sistema?** Si guarda y además publica, seguís teniendo dual write.
2. **¿Elegiste la variante a propósito?** Stream directo por simplicidad, outbox por contrato y reproceso.
3. **¿La Lambda revisa cada mensaje que publicó?** Un 200 no alcanza.
4. **¿Hay un límite de reintentos y un destino de fallos?** El valor por defecto puede trabar un shard todo un día.
5. **¿Los consumidores toleran duplicados y desorden?** Id único y número de versión en cada evento.
6. **¿Hay una alarma sobre `IteratorAge` y otra sobre los fallos?** El stream olvida a las 24 horas.

## Conclusión
El dual write no se arregla coordinando mejor dos escrituras, sino haciendo una sola. En AWS, DynamoDB Streams y una Lambda te dan casi todo lo necesario sin sumar servidores.

El "casi" es la parte que te toca a vos: consumidores idempotentes, límites de reintentos y una alarma que suene mucho antes de las 24 horas. Sin eso, el evento de Ana se puede perder igual. Solo que un poco más tarde.

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
