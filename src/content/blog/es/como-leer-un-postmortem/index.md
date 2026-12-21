---
title: 'Cómo leer un postmortem: lo que tienen en común las grandes caídas de internet'
summary: 'AWS, Cloudflare, Google Cloud y CrowdStrike tiraron media internet en el último año y medio, y los cuatro publicaron qué pasó. Leídos juntos, cuentan la misma historia: un cambio chico, un bug que esperaba hace meses y una recuperación más difícil que la caída. Cómo leer un postmortem, y seis patrones para buscar en tu propio sistema.'
date: '2026-12-16'
draft: false
tags:
  - SRE
  - Postmortem
  - Reliability
  - DistributedSystems
  - SystemDesign
---

## Contenido
- [La escena](#la-escena)
- [Qué es un postmortem (y qué no)](#qué-es-un-postmortem-y-qué-no)
- [Cómo leerlo: cinco preguntas](#cómo-leerlo-cinco-preguntas)
- [Cuatro caídas en dos minutos cada una](#cuatro-caídas-en-dos-minutos-cada-una)
- [Los seis patrones que se repiten](#los-seis-patrones-que-se-repiten)
- [No hay una causa raíz](#no-hay-una-causa-raíz)
- [Cómo usar esto en tu trabajo](#cómo-usar-esto-en-tu-trabajo)
- [Dónde seguir leyendo](#dónde-seguir-leyendo)
- [Conclusión](#conclusión)

## La escena
El 20 de octubre de 2025 te levantaste y no andaba nada: ni Fortnite, ni Snapchat, ni el timbre Ring de tu vecino. Ese mismo día los medios ya tenían la explicación: "fue un problema de DNS en AWS". Y ahí quedó la historia para casi todo el mundo.

Tres días después, AWS publicó [un documento larguísimo](https://aws.amazon.com/message/101925/) explicando qué había pasado minuto a minuto. Lo leyó muy poca gente. Es una lástima, porque ahí estaba lo interesante: el DNS fue apenas el primer síntoma. El problema de fondo era una race condition latente, escondida en un sistema de automatización, y lo que hizo que la caída durara casi 15 horas no fue el DNS sino lo que pasó **después**, cuando intentaron recuperarse.

Ese documento se llama **postmortem**, y es probablemente la mejor fuente de aprendizaje gratis que existe en nuestra industria. Empresas que gastan millones en confiabilidad te cuentan, con detalle, cómo se les rompió todo. Este post es una guía para leerlos bien, y para ver qué tienen en común cuatro de las caídas más grandes de los últimos tiempos.

## Qué es un postmortem (y qué no)
Un postmortem es el documento que se escribe después de un incidente para responder tres cosas: **qué pasó, por qué pasó y qué vamos a cambiar** para que no vuelva a pasar.

Lo que **no** es: un informe para encontrar culpables. Google, que popularizó la práctica, insiste en que tiene que ser [blameless](https://sre.google/sre-book/postmortem-culture/): se asume que todos actuaron de buena fe con la información que tenían. La razón es práctica. Si escribir un postmortem puede terminar con alguien despedido, la gente esconde información, y un postmortem con información escondida no sirve para nada.

La mayoría tiene más o menos la misma estructura, y cada parte responde una pregunta distinta:

![Las seis secciones de un postmortem y la pregunta que responde cada una](/photos/postmortem-anatomy.svg)

El error más común al leerlos es quedarse con el resumen. El resumen te dice qué pasó. Lo que te sirve para tu trabajo está en el por qué y en la línea de tiempo.

## Cómo leerlo: cinco preguntas
Cuando leo un postmortem, busco respuestas a estas cinco preguntas, en este orden.

**1. ¿Qué cambió?** Casi todo incidente empieza con un cambio: un deploy, una configuración, una migración, un pico de tráfico. Es el **disparador**. Encontrarlo es fácil, porque suele estar en el primer párrafo.

**2. ¿Qué ya estaba roto?** Esta es la pregunta importante. El disparador casi nunca es "el problema": es la chispa. Lo que importa es por qué una chispa chica pudo incendiar todo. Buscá frases como "latente", "nunca se había ejecutado", "supuesto" o "límite". Ahí están las **condiciones latentes**: bugs, límites o supuestos que estaban ahí hace meses esperando el cambio justo.

**3. ¿Cuánto tardaron en darse cuenta, y cuánto en arreglarlo?** Mirá la línea de tiempo y medí los huecos. Hay tres que te dicen mucho:

- **Detectar:** desde que empieza el impacto hasta que alguien se entera.
- **Entender:** desde que se enteran hasta que saben qué está pasando.
- **Recuperar:** desde que saben qué pasa hasta que todo vuelve a la normalidad.

Casi siempre, detectar es rápido. Lo que se estira es entender y recuperar. Mirá la línea de tiempo de Cloudflare del 18 de noviembre de 2025:

![Línea de tiempo de la caída de Cloudflare: detección en 3 minutos, casi 3 horas para entender y frenar el problema](/photos/postmortem-timeline.svg)

La alerta automática saltó 3 minutos después de que empezaran los errores. Excelente. Pero recién 3 horas después pararon el archivo que estaba rompiendo todo. Ese hueco es lo que hay que estudiar.

**4. ¿Por qué fue tan grande?** Un bug que rompe un servidor es un mal día. Un bug que rompe todos los servidores del mundo al mismo tiempo es un titular. La diferencia está en el **radio de impacto**: cuánto del sistema alcanzó el cambio antes de que alguien pudiera frenarlo.

**5. ¿Las acciones atacan la causa o el síntoma?** Al final de cada postmortem hay una lista de acciones. Leelas con ojo crítico. "Arreglamos el bug" es un síntoma. "Todo cambio a binarios críticos va a estar detrás de un feature flag, apagado por defecto" es una causa. Las buenas acciones cambian el sistema para que **la próxima** chispa no prenda fuego, no solo esta.

## Cuatro caídas en dos minutos cada una
Para ver los patrones, elegí cuatro postmortems recientes y públicos. Todos son de empresas con equipos de confiabilidad de primer nivel. Ese es justamente el punto.

### AWS, us-east-1 (19 y 20 de octubre de 2025)
DynamoDB usa un sistema automático para mantener sus registros DNS: un **Planner** genera "planes" con las IPs que deberían estar activas y varios **Enactors** los aplican. Uno de los Enactors se trabó reintentando y quedó aplicando un plan **viejo**. Mientras tanto, otro Enactor aplicó el plan nuevo y, como limpieza, borró los planes viejos... justo el que el primero acababa de aplicar. Resultado: el registro DNS de DynamoDB en us-east-1 quedó **vacío**.

La automatización no pudo repararse sola y hizo falta intervención manual. DynamoDB volvió en unas 3 horas, pero el problema de verdad vino después: el sistema que administra los servidores físicos de EC2 (DWFM) acumuló tanto trabajo pendiente que entró en lo que AWS llama un "colapso congestivo": los reintentos expiraban, se reencolaban y nunca avanzaban. Lanzar instancias nuevas de EC2 falló hasta las 10:36 AM, y todo terminó a las 2:20 PM. ([Postmortem de AWS](https://aws.amazon.com/message/101925/))

### Cloudflare (18 de noviembre de 2025)
Un cambio de permisos en una base ClickHouse hizo que una query empezara a devolver **filas duplicadas**. Esa query arma un archivo de configuración para el sistema anti-bots, que se regenera cada 5 minutos y se distribuye a toda la red. El archivo pasó a tener más de 200 features. El proxy tenía un límite de 200 (usaban unas 60), y al superarlo, el código en Rust entró en pánico: `called Result::unwrap() on an Err value`.

Dos detalles hicieron todo más confuso. Primero, el cambio de permisos se estaba aplicando de a poco en el cluster, así que algunos archivos salían bien y otros mal: el sistema se caía y volvía cada pocos minutos, algo que parecía un ataque. Segundo, por pura casualidad, la página de estado de Cloudflare (que ni siquiera está en su infraestructura) también se cayó. Parte del equipo pensó que los estaban atacando. ([Postmortem de Cloudflare](https://blog.cloudflare.com/18-november-2025-outage/))

### Google Cloud (12 de junio de 2025)
El 29 de mayo, Google agregó a Service Control (el sistema que valida cuotas y permisos en todas sus APIs) un chequeo nuevo de políticas de cuota. Se desplegó región por región, con cuidado. Pero el camino de código nuevo **nunca se ejecutó** durante ese despliegue, porque hacía falta una política específica para activarlo.

El 12 de junio alguien insertó esa política. Tenía campos vacíos. El código nuevo no manejaba ese caso, hubo un null pointer y los binarios entraron en un loop de crashes. Como esa política se replica **a todo el mundo en segundos**, se cayó todo junto. Tenían un "botón rojo" para apagar esa funcionalidad y lo activaron en 40 minutos. Pero en us-central1, cuando miles de tareas reiniciaron al mismo tiempo, todas fueron juntas a la misma base de datos sin backoff aleatorio y la saturaron. Esa región tardó casi 3 horas en volver. ([Reporte de Google](https://status.cloud.google.com/incidents/ow5i3PPK96RduMcb1SsW))

### CrowdStrike (19 de julio de 2024)
El más famoso. CrowdStrike mandó una actualización de contenido (no de código) a su agente de seguridad, que corre dentro del kernel de Windows. Esa actualización usaba por primera vez el campo número 21 de una plantilla. El código que la interpretaba solo le pasaba 20. Lectura fuera de los límites de memoria, pantalla azul y loop de reinicios.

El validador de contenido no lo detectó porque tenía su propio bug. La actualización llegó a **todas las máquinas conectadas a la vez** durante 78 minutos (de 04:09 a 05:27 UTC), y Microsoft estimó [8,5 millones de equipos afectados](https://blogs.microsoft.com/blog/2024/07/20/helping-our-customers-through-the-crowdstrike-outage/). Revertir el archivo fue rápido. Recuperar las máquinas no: muchas había que arrancarlas a mano en modo seguro, una por una, a veces con la clave de BitLocker en la mano. ([RCA de CrowdStrike](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf))

## Los seis patrones que se repiten
Si ponés los cuatro uno al lado del otro, empiezan a rimar:

![Matriz de seis patrones contra cuatro caídas: casi todos los patrones aparecen en casi todas](/photos/postmortem-patterns.svg)

**1. Lo disparó un cambio de datos o de configuración, no un deploy de código.** Una política de cuota, un archivo de features, un archivo de contenido, un plan de DNS. Los cuatro pasaron por algún tipo de control, pero ninguno pasó por el proceso de despliegue gradual que sí tiene el código. Tratamos la configuración como si fuera segura, y en realidad es código que no compilamos.

**2. El bug estaba latente desde antes.** La race condition de AWS estaba latente en la automatización. El límite de 200 de Cloudflare estaba en el código hace tiempo. El código de Google se desplegó dos semanas antes. La plantilla de CrowdStrike existía desde febrero. Ninguno de estos incidentes se "creó" ese día: se **activó** ese día. Que un código esté en producción sin fallar no significa que funcione: puede significar que nunca se ejecutó.

**3. El cambio llegó a todos de una vez.** Google replicó la política al mundo en segundos. Cloudflare distribuyó el archivo a toda la red cada 5 minutos. CrowdStrike mandó la actualización a todos los clientes al mismo tiempo. Si el cambio hubiera llegado primero al 1% de los servidores, el incidente habría sido una línea en un dashboard. AWS aparece con "~" en la matriz porque su caída fue regional (us-east-1). Pero como muchísimos servicios dependen de esa región, el efecto fue casi global igual.

**4. Un supuesto sobre el input nunca se validó.** "Nunca va a haber más de 200 features." "Los campos de la política nunca van a venir vacíos." "Siempre va a haber 21 inputs." Los tres supuestos eran razonables, y los tres eran falsos. Fijate lo que Cloudflare puso en su primera acción: tratar los archivos de configuración que **genera Cloudflare** "de la misma forma que tratamos el input de usuarios". Que lo hayas generado vos no lo hace confiable. (El "~" de AWS: su chequeo de que el plan no estuviera viejo existía, pero corría al principio y quedó desactualizado para cuando se aplicó el plan.)

**5. Recuperarse costó más que romperse.** En AWS, el DNS se arregló en 3 horas y el colapso de EC2 duró 8 más. En Google, el botón rojo estuvo en 40 minutos y us-central1 tardó casi 3 horas por la manada de reinicios. En CrowdStrike, revertir tomó 78 minutos y arreglar las máquinas, días. Un sistema que se cae entero y vuelve entero, todo a la vez, genera su propio pico de tráfico. Si leíste mi post sobre [por qué se caen las páginas cuando salen las entradas](/blog/rate-limiting-sala-de-espera), es el mismo fenómeno, pero el que te ataca sos vos mismo.

**6. Las herramientas para diagnosticar también fallaron.** La página de estado de Cloudflare se cayó (por casualidad) y desvió la investigación hacia un ataque. La de Google estuvo caída casi una hora, así que los clientes no tenían información. Cuando tu sistema de monitoreo, tu página de estado o tu acceso de emergencia dependen de lo mismo que se rompió, te quedás a oscuras justo cuando más luz necesitás.

## No hay una causa raíz
Si buscás "la causa" de cualquiera de estos incidentes, vas a encontrar varias. ¿La caída de Google fue culpa del null pointer, de la política con campos vacíos, de la falta de feature flag, de la replicación global o de la falta de backoff? La respuesta honesta es: de todo eso junto.

Hay un modelo clásico de la industria aeronáutica y de la medicina que lo explica muy bien, el **modelo del queso suizo**. Cada capa de protección de un sistema es una feta de queso con agujeros. Ninguna es perfecta. El incidente pasa cuando los agujeros de todas las fetas se alinean:

![El incidente de Google Cloud como cuatro fetas de queso suizo con los agujeros alineados](/photos/postmortem-swiss-cheese.svg)

Richard Cook lo resumió en un texto cortito que todo dev debería leer, [How Complex Systems Fail](https://how.complexsystems.fail/): los sistemas complejos funcionan siempre en modo degradado, con varias fallas latentes conviviendo, y los incidentes graves necesitan **varias** fallas al mismo tiempo. Buscar una sola causa raíz te hace arreglar una feta y dejar las otras con los agujeros donde estaban.

Por eso los mejores postmortems no tienen una sección "Causa raíz" sino "Factores contribuyentes". Y por eso las buenas acciones atacan varias capas a la vez. Google no se limitó a arreglar el null pointer: se comprometió a poner feature flags en todos los cambios a binarios críticos, a que Service Control falle "abierto" (dejando pasar en vez de bloquear), a propagar los datos globales de forma incremental y a revisar el backoff en todos sus sistemas.

## Cómo usar esto en tu trabajo
No hace falta trabajar en AWS para que esto te sirva. Estas son las preguntas que me llevo para cualquier sistema, desde una API con tres endpoints hasta una plataforma con cien servicios:

- **¿Tu configuración tiene despliegue gradual?** Si un cambio en una variable, un feature flag o una tabla de parámetros llega a todos los servidores a la vez, tenés el patrón 3 esperando.
- **¿Qué pasa si un archivo o una fila que "nunca" viene mal, viene mal?** Buscá en tu código los `unwrap()`, los `!` de TypeScript, los `.get()` sin chequeo, los arrays de tamaño fijo. Cada uno es un supuesto.
- **Cuando falla una dependencia, ¿tu servicio falla abierto o cerrado?** Para un chequeo de cuota, dejar pasar puede ser mejor que bloquear todo. Para un chequeo de pagos, al revés. Tiene que ser una decisión, no un accidente.
- **¿Tus reintentos tienen backoff aleatorio?** Si mil instancias reinician juntas y todas golpean la base en el mismo segundo, el arreglo se convierte en el próximo incidente.
- **¿Hay código en producción que nunca se ejecutó?** Un camino de error, una rama para un caso raro, una funcionalidad que espera una configuración específica. Ese código no está probado por estar en producción.
- **¿Tu página de estado y tu monitoreo dependen de tu propia infraestructura?** Si se cae todo, ¿cómo te enterás y cómo le avisás a tus usuarios?
- **¿Tenés un botón rojo?** Google lo tenía y le ahorró horas. Un kill switch para apagar una funcionalidad sin desplegar es barato de construir y vale oro en el peor día.

Y un hábito: **leé un postmortem por semana.** Tarda 15 minutos y es entrenamiento para el día en que el incidente sea tuyo.

## Dónde seguir leyendo
- **[danluu/post-mortems](https://github.com/danluu/post-mortems):** una colección enorme de postmortems públicos, ordenados por tipo de falla. Es un buen lugar para arrancar.
- **[El blog de Cloudflare, etiqueta post-mortem](https://blog.cloudflare.com/tag/post-mortem/):** probablemente los postmortems mejor escritos de la industria, con mucho detalle técnico.
- **[Postmortem Culture, del libro de SRE de Google](https://sre.google/sre-book/postmortem-culture/):** cómo escribirlos, cómo revisarlos y por qué tienen que ser blameless.
- **[How Complex Systems Fail](https://how.complexsystems.fail/):** 18 puntos sobre por qué fallan los sistemas complejos. Se lee en 10 minutos y te cambia la forma de pensar los incidentes.
- **[Post-Event Summaries de AWS](https://aws.amazon.com/premiumsupport/technology/pes/):** todos los resúmenes públicos de grandes eventos de AWS.

## Conclusión
Cuatro empresas distintas, con stacks distintos, en años distintos, y los postmortems cuentan casi la misma historia:

- **Un cambio chico**, casi siempre de configuración o de datos, no de código.
- **Un bug que llevaba meses esperando** ese cambio exacto.
- **Una propagación instantánea** que convirtió un error local en uno global.
- **Un supuesto sobre el input** que nadie validó porque "nunca va a pasar".
- **Una recuperación más difícil que la caída**, porque volver todos juntos es otro pico de carga.
- **Herramientas de diagnóstico** que dependían de lo que se había roto.

La próxima vez que un servicio enorme se caiga y los titulares digan "fue el DNS", esperá unos días y buscá el postmortem. El DNS va a ser la primera línea. Lo que te sirve está en las demás.

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
