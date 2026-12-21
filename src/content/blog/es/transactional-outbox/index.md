---
title: 'Guardaste la transferencia, pero el evento nunca salió: el problema del dual write y el Transactional Outbox'
summary: 'Guardar en la base y publicar en Kafka parecen dos líneas inofensivas, pero sin una transacción en común un crash en el medio deja plata movida sin que nadie se entere, o notificaciones de transferencias que nunca existieron. Qué es el dual write, por qué los arreglos obvios no funcionan y cómo lo resuelve el Transactional Outbox, con polling o CDC.'
date: '2027-01-05'
draft: true
tags:
  - SystemDesign
  - DistributedSystems
  - Microservices
  - Kafka
  - Postgres
---

## Contenido
- [La escena](#la-escena)
- [Qué es el dual write](#qué-es-el-dual-write)
- [Los arreglos que no arreglan nada](#los-arreglos-que-no-arreglan-nada)
- [El patrón: el evento viaja con los datos](#el-patrón-el-evento-viaja-con-los-datos)
- [Dos formas de vaciar la outbox](#dos-formas-de-vaciar-la-outbox)
- [Lo que el outbox no resuelve](#lo-que-el-outbox-no-resuelve)
- [Operarlo en producción](#operarlo-en-producción)
- [Cómo lo hacen otros](#cómo-lo-hacen-otros)
- [Cuándo no lo necesitás](#cuándo-no-lo-necesitás)
- [Checklist](#checklist)
- [Conclusión](#conclusión)

## La escena
Ana abre la app de su billetera virtual y le transfiere $50.000 a Juan. El servicio de transferencias hace dos cosas, una atrás de la otra:

1. Guarda la transferencia en Postgres: le resta a Ana, le suma a Juan, commit.
2. Publica un evento `TransferCompleted` en Kafka.

De ese evento cuelgan otros tres servicios: el que le manda a Juan la notificación "Te transfirieron $50.000", el de antifraude, que analiza cada movimiento, y el que genera el comprobante y se lo manda por mail a Ana.

Ahora imaginá que justo entre el paso 1 y el paso 2 el pod se reinicia por un deploy. La plata se movió, pero el evento nunca salió. Juan no recibe ninguna notificación, Ana no tiene comprobante y, lo peor, antifraude nunca vio ese movimiento. Nadie se va a dar cuenta hasta que Juan llame a soporte o una auditoría encuentre el agujero.

¿Y si invertimos el orden, primero publicamos y después guardamos? Peor. Si el commit falla (una constraint, un deadlock, un timeout), a Juan le llega "Te transfirieron $50.000" por una transferencia que nunca existió. Ese es probablemente el ticket de soporte más caro que puede tener una fintech.

Este problema tiene nombre: **dual write**. Y la solución más usada tiene otro: **Transactional Outbox**.

## Qué es el dual write
Hay dual write cada vez que una operación escribe en **dos sistemas que no comparten una transacción**: base y broker, base y caché, base y un índice de búsqueda. El problema es que pueden fallar **por separado**, y el resultado depende del momento exacto en que se cortó todo. Hay cuatro finales posibles:

![Los cuatro finales posibles de un dual write: todo bien, evento perdido, evento fantasma o timeout ambiguo](/photos/outbox-dual-write.svg)

El cuarto caso es el más traicionero: publicaste y no llegó la confirmación. Si reintentás, puede salir dos veces; si no, puede no haber salido nunca.

Y lo importante: **no es un bug de tu código**. Podés escribir las dos líneas perfectas y el problema sigue ahí, porque vive en el hueco entre ellas.

## Los arreglos que no arreglan nada
Cuando un equipo descubre esto, casi siempre prueba alguno de estos arreglos. Ninguno cierra el hueco.

**Publicar dentro de la transacción, antes del commit.** Es el caso del evento fantasma: si el commit falla después de publicar, el evento ya salió y no hay forma de "despublicarlo". Encima la transacción queda abierta esperando la red, con locks tomados.

**Reintentar.** Ayuda con errores transitorios, pero si el proceso muere, los reintentos mueren con él. Nadie se acuerda de que había algo pendiente.

**Transacciones distribuidas (2PC / XA).** Un coordinador les pregunta a la base y al broker si están listos y después les dice que confirmen. Pero Kafka no participa de transacciones XA, y la mayoría de los brokers modernos tampoco. Y aunque pudieran, 2PC suma latencia y acopla la disponibilidad de los dos sistemas.

**Las transacciones de Kafka.** Garantizan que varias escrituras **dentro de Kafka** se confirmen todas o ninguna. Tu base no forma parte de eso: el hueco sigue igual.

**Publicar en un thread o goroutine aparte.** El evento vive en la memoria del proceso. Si el proceso muere, se perdió. Solo cambiaste el hueco de lugar.

Todos estos arreglos comparten el mismo defecto: intentan coordinar dos sistemas. La salida es dejar de hacerlo.

## El patrón: el evento viaja con los datos
La idea del Transactional Outbox es casi obvia una vez que la ves: **si no podés escribir en dos sistemas de forma atómica, escribí en uno solo**.

En lugar de publicar el evento en Kafka, lo guardás en una tabla más de tu propia base, la **outbox**, dentro de la **misma transacción** que guarda la transferencia. Como es una transacción local de Postgres, la garantía es la de siempre: o se guardan las dos cosas, o ninguna.

Después, un proceso aparte, el **relay**, lee la outbox y publica en Kafka lo que todavía no se publicó.

![Arquitectura del Transactional Outbox: la transferencia y el evento se guardan en la misma transacción, y un relay los publica en Kafka](/photos/outbox-architecture.svg)

Fijate qué pasó con los cuatro finales de antes:

- **Evento perdido:** imposible. Si la transferencia está commiteada, el evento también, porque se guardaron juntos. Si el relay se cae, el evento sigue en la tabla esperando.
- **Evento fantasma:** imposible. Si la transacción hace rollback, la fila de la outbox tampoco existe. No hay nada que publicar.
- **Timeout ambiguo:** deja de ser un problema de datos. Si el relay no sabe si Kafka recibió el mensaje, lo vuelve a mandar. Como vamos a ver, eso se resuelve del lado del consumidor.

La tabla es muy simple (está en el diagrama): un id único por evento, de qué entidad habla (aggregate_type y aggregate_id), qué pasó, el payload y cuándo se publicó. Y un detalle de diseño: el evento no es "la fila de transfers copiada", es un **contrato** con los otros servicios. Podés cambiar cómo guardás las transferencias sin romperle nada a nadie.

El precio es que publicar pasa a ser **asíncrono**: entre el commit y Kafka pasan milisegundos, o segundos si el relay está atrasado. Para notificaciones o antifraude está perfecto. A cambio, el evento **siempre** llega.

## Dos formas de vaciar la outbox
El relay es la pieza que más decisiones tiene. Hay dos maneras de construirlo, y Chris Richardson las nombra en [su catálogo de patrones](https://microservices.io/patterns/data/transactional-outbox.html) como polling publisher y transaction log tailing.

![Comparación entre polling y CDC para leer la outbox](/photos/outbox-polling-vs-cdc.svg)

### Polling
Un proceso consulta la tabla cada tantos milisegundos: "dame los próximos 100 eventos sin publicar, en orden". Los publica en Kafka y los marca como publicados.

Si corrés varias instancias del relay (y deberías, para no tener un único punto de falla), necesitás que no agarren los mismos eventos. En Postgres eso se resuelve con `FOR UPDATE SKIP LOCKED`: cada instancia bloquea las filas que toma, y las otras simplemente las saltean en lugar de quedarse esperando.

Es la opción más simple: solo tu base y un proceso. Lo que cuesta: la latencia es el intervalo de polling, y la base recibe consultas aunque no haya nada nuevo.

Y una trampa muy común: guardar el último id publicado y pedir "todo lo que tenga id mayor a ese". Parece razonable, pero los ids de una secuencia se asignan cuando se hace el INSERT, no cuando se hace el commit. Si la transacción que tomó el id 100 tarda más que la que tomó el 101, el relay puede ver el 101, avanzar el puntero, y el 100 aparece un instante después, cuando ya nadie lo va a buscar. Un evento perdido, justo lo que queríamos evitar. Por eso es más seguro buscar por "lo que no tiene published_at" que por "lo que viene después del último".

### CDC: leer el log de la base
La otra opción es no consultar la tabla nunca. Toda base de datos seria escribe cada cambio en un log antes de aplicarlo: en Postgres es el WAL, en MySQL el binlog. Un conector de **Change Data Capture** se engancha a ese log y ve cada INSERT en la outbox en el momento en que se commitea.

La herramienta más conocida para esto es [Debezium](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html), que incluso trae un componente específico para este patrón, el **Outbox Event Router**. Lee las filas de la outbox y las manda a un topic según el tipo de agregado (todos los eventos de transferencias van a un mismo topic). Además usa el aggregate_id como key del mensaje, así todos los eventos de una misma transferencia caen en la misma partición y conservan su orden.

Hay un truco elegante que describe Gunnar Morling en [el post original de Debezium sobre el patrón](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/): como el conector lee el log y no la tabla, podés insertar el evento y borrarlo **en la misma transacción**. El INSERT queda en el log, Debezium lo publica e ignora el DELETE. La tabla queda siempre vacía y no ocupa espacio.

Ganás latencia de milisegundos, cero consultas extra y eventos en el orden real de commit. Pagás con operar Debezium (normalmente sobre Kafka Connect) y entender los replication slots: un slot le dice a la base "no borres el WAL que no leí". Si el conector se frena y nadie se entera, el WAL crece hasta llenar el disco.

### Cuál elegir
Por defecto, **empezá con polling**: un relay que consulta cada 100 o 500 ms alcanza para la mayoría de los sistemas y no suma infraestructura. Pasá a CDC cuando la latencia o la carga te lo pidan, o si ya tenés Kafka Connect andando.

Y si usás Postgres, hay una tercera variante que vale la pena conocer: la función `pg_logical_emit_message`, que escribe un mensaje directamente en el WAL, como parte de la transacción actual, sin pasar por ninguna tabla. Un conector CDC lo lee igual que cualquier otro cambio. Es un outbox sin outbox.

## Lo que el outbox no resuelve
El outbox te garantiza que ningún evento se pierde. No te garantiza que cada evento llegue **una sola vez**.

Si el relay publica el evento y se cae justo antes de marcarlo, al volver lo publica de nuevo. Como dice Richardson sin vueltas: el relay puede publicar un mensaje más de una vez. Con CDC pasa lo mismo si el conector se reinicia antes de guardar hasta dónde leyó.

Eso es entrega **at-least-once**, y por eso **los consumidores tienen que ser idempotentes**: procesar el mismo evento dos veces tiene que tener el mismo efecto que procesarlo una.

![El relay se cae después de publicar, el evento sale dos veces y el consumidor descarta el duplicado con su tabla inbox](/photos/outbox-delivery.svg)

La forma más común es el reflejo del outbox del otro lado, el **inbox**: el consumidor guarda el id de cada evento que procesó, en la misma transacción que su propio efecto. Cuando llega un evento, primero se fija si ya lo tiene. Si lo tiene, lo descarta. Por eso el id del evento es tan importante. Si querés profundizar en esto, lo desarrollé en [Idempotencia: cómo diseñar sistemas que sobreviven a los reintentos](/blog/que-es-la-idempotencia) y lo puse a prueba en [Idempotencia en la práctica](/blog/idempotencia-en-la-practica).

La combinación es la que importa: **at-least-once del lado del productor + idempotencia del lado del consumidor = efecto exactly-once**. Juan recibe una sola notificación, aunque el evento haya viajado dos veces.

El otro punto es el **orden**. El outbox no te da un orden global entre todos los eventos del sistema, y casi nunca lo necesitás. Lo que sí necesitás es que los eventos de una misma entidad lleguen en orden: que `TransferCreated` llegue antes que `TransferCompleted`. Eso se logra usando el aggregate_id como key de partición en Kafka, y con un relay que publique en orden por agregado.

Ojo con un detalle: si corrés varias instancias de relay con `SKIP LOCKED`, dos eventos de la misma transferencia pueden quedar en manos de instancias distintas y salir en el orden equivocado. Si el orden te importa, repartí el trabajo por agregado (cada instancia se encarga de un rango de aggregate_id) o dejá una sola instancia activa con otra en espera. CDC no tiene este problema, porque lee el log en el orden del commit.

## Operarlo en producción
El patrón es simple en un diagrama. En producción aparecen algunas cosas que conviene tener en cuenta desde el día uno.

**La tabla crece.** Borrá los eventos publicados después de unos días, o particioná por fecha y tirá particiones enteras, que es mucho más barato que un DELETE masivo.

**La métrica que importa es el lag.** No alcanza con saber si el relay está vivo. Lo que hay que mirar es **la antigüedad del evento pendiente más viejo**. Si ese número crece, algo se trabó, aunque todos los procesos parezcan sanos. Con CDC, el equivalente es cuánto WAL retiene el replication slot.

**Eventos venenosos.** Si un evento no se puede publicar, el relay no puede reintentarlo para siempre bloqueando a los que vienen detrás. Hace falta un límite de reintentos y un lugar donde dejarlo para revisarlo a mano.

**El relay también es un servicio.** Si se cae, nada se pierde, pero nada sale. Para Juan, una notificación que no llega no llega, aunque esté "en la outbox". Necesita alertas y más de una instancia.

## Cómo lo hacen otros
El ejemplo más interesante que encontré es el de **SeatGeek**, la plataforma de venta de entradas. En [un post de febrero de 2025](https://chairnerd.seatgeek.com/transactional-outbox-pattern/) su equipo de Data Platform cuenta que el enfoque de publicar directo desde los servicios tenía exactamente el problema del dual write: sin garantías transaccionales, los datos quedaban inconsistentes.

Eligieron el Transactional Outbox, con Postgres, Kafka y Debezium corriendo sobre Kafka Connect. Pero con una vuelta de tuerca: **no tienen tabla outbox**. Los servicios escriben el evento directamente en el WAL con `pg_logical_emit_message`, dentro de la transacción, y Debezium lo levanta desde ahí. Como el router que trae Debezium no les servía para este caso, escribieron su propio componente, integrado con el schema registry, y armaron una librería en Python (después también en C#) para que publicar un evento sea una sola llamada desde cualquier servicio.

Una alternativa que vas a ver mencionada seguido es hacer **CDC directo sobre las tablas de negocio**, sin outbox: que Debezium lea los cambios de la tabla transfers y los publique tal cual. Funciona, pero tiene un costo escondido: tu esquema interno se vuelve un contrato público. Cualquier cambio de columna rompe a los consumidores. La outbox existe justamente para separar "cómo guardo los datos" de "qué le cuento al resto del sistema".

## Cuándo no lo necesitás
El outbox cuesta una tabla, un proceso y una métrica más. No siempre vale la pena.

- **Si solo hay un sistema.** Si todo lo que necesitás pasa dentro de la misma base, una transacción común alcanza. No hay dual write.
- **Si el evento es best-effort.** Un evento de analytics que se pierde una vez cada tanto probablemente no justifique la infraestructura. Una notificación de plata, sí.
- **Si ya usás Event Sourcing.** Cuando el log de eventos es la fuente de verdad, publicar es leer ese log. El problema desaparece por diseño (de eso vamos a hablar en un próximo post).

Y si estás coordinando varios servicios en un proceso largo, como una compra que reserva stock, cobra y despacha, el outbox es la pieza que hace confiable cada paso de un [patrón Saga](/blog/saga-pattern-orquestacion). Se complementan.

## Checklist
Si tu servicio guarda algo y después avisa a otros, revisá esto:

1. **¿Hay dos escrituras sin transacción en común?** Base y broker, base y caché, base y API externa. Si la respuesta es sí, tenés dual write.
2. **¿El evento se guarda en la misma transacción que los datos?** Si no, no hay garantía.
3. **¿El relay corre en más de una instancia sin pisarse?** `SKIP LOCKED` con polling, o un solo conector con CDC.
4. **¿Los consumidores son idempotentes?** Cada evento con un id único, y un inbox o una restricción única del otro lado.
5. **¿Los eventos de una misma entidad mantienen el orden?** aggregate_id como key de partición.
6. **¿Medís el lag?** La antigüedad del evento pendiente más viejo, con una alerta.

## Conclusión
El dual write no aparece en los tests ni en la demo. Aparece el día que un deploy reinicia un pod en el milisegundo justo, y la plata queda en una cuenta sin que ningún otro sistema se entere.

El Transactional Outbox lo resuelve dejando de coordinar dos sistemas: el evento viaja en la misma transacción que los datos y un proceso aparte se encarga de que llegue. Del otro lado ponés idempotencia, porque "llega siempre" viene con "a veces llega dos veces".

No es un patrón glamoroso, pero es la diferencia entre un sistema que casi siempre avisa y uno que avisa siempre. Cuando lo que se mueve es plata, esa diferencia es todo.

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
