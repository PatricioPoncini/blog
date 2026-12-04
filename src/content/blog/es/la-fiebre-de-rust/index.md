---
title: 'La fiebre de Rust: ¿Moda o cambio de fondo?'
summary: 'Discord, Cloudflare, Android, Linux, GitHub y ahora Laravel. Un repaso por las empresas que migraron a Rust, qué resultados obtuvieron según sus propias fuentes y qué tuvieron que pagar a cambio.'
date: '2026-12-04'
draft: false
tags:
  - Rust
  - Go
  - Performance
  - Backend
  - MemorySafety
---

## Contenido
- [La escena: Laravel ahora también es Rust](#la-escena-laravel-ahora-también-es-rust)
- [El dato que nadie mira del benchmark](#el-dato-que-nadie-mira-del-benchmark)
- [Quiénes ya migraron](#quiénes-ya-migraron)
- [Por qué ahora](#por-qué-ahora)
- [Qué ofrece Rust que no ofrecen los demás](#qué-ofrece-rust-que-no-ofrecen-los-demás)
- [Lo que cuesta](#lo-que-cuesta)
- [¿Deberías migrar?](#deberías-migrar)
- [Conclusión](#conclusión)

## La escena: Laravel ahora también es Rust
El 1 de diciembre de 2026, Taylor Otwell publicó en el blog oficial: "Today we are releasing the first beta of Laravel Rust". No se trata de una librería ni de un binding. Es Laravel, el framework de PHP, rediseñado para Rust y construido de punta a punta sobre Axum y Tokio. La idea es declararlo estable después de unas seis a ocho semanas de feedback.

Laravel PHP sigue existiendo. El anuncio aclara que va a seguir teniendo mantenimiento y soporte completo.

Lo que más llamó la atención fue el número que acompañó el anuncio: **1.774 requests por segundo contra 97 de Laravel PHP**, con la misma aplicación y el mismo tamaño de instancia. Unas 18 veces más.

El tema me toca de cerca. En una experiencia anterior desarrollé desde cero con Rust un sistema de rankings y recompensas para una plataforma de juegos en línea, así que conozco de primera mano lo que Rust ofrece y también lo que cuesta.

Laravel no es el primero en dar este paso. Es el último de una lista que ya incluye a Discord, Cloudflare, Microsoft, Google, el kernel de Linux, OpenAI y GitHub. En este post intento separar el hype de los datos: Qué migró cada uno, qué resultados obtuvo según sus propias fuentes y qué tuvo que pagar a cambio.

Fuentes: [Introducing Laravel for Rust](https://laravel.com/blog/introducing-laravel-for-rust) · [Laravel Rust and Laravel Cloud for every framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework)

## El dato que nadie mira del benchmark
El 18x es real, pero vale la pena leer el [post del benchmark](https://laravel.com/blog/laravel-rust-benchmark) completo, porque cuenta bastante más que ese número.

El setup es el siguiente: Cada app corre en una instancia Pro 4 GiB de Laravel Cloud con MySQL, y un generador de carga (k6) sube de 1 a 2.000 requests por segundo durante 20 minutos. El tráfico es de solo lectura: El 80% va al listado paginado `/api/v1/chirps` y el 20% al detalle `/api/v1/chirps/:id`. El número que se reporta es **la mejor ventana de 10 segundos**, no un promedio sostenido.

El detalle más interesante es que no compararon solo Rust contra PHP. Compararon siete frameworks.

| Framework | Lenguaje | Req/s (mejor ventana) | p99 (ms) | RAM |
|---|---|---|---|---|
| Laravel Rust | Rust | **1.774** | **137** | 179M |
| Rocket | Rust | 1.623 | 213 | 146M |
| Beego | Go | 1.596 | 940 | 159M |
| Laravel Go | Go | 1.294 | 299 | 380M |
| Rails | Ruby | 253 | 283 | 252M |
| Django | Python | 183 | 987 | 147M |
| Laravel PHP | PHP | 97 | 2.707 | 481M |

Si se mira con atención, Beego, un framework de Go, queda a un 10% de Laravel Rust en throughput. El salto grande no está entre Rust y Go, está entre **los lenguajes compilados y los interpretados**. Pasar de PHP a cualquiera de los cuatro primeros ya multiplica el throughput por más de 13.

Donde Rust sí se diferencia es en la cola de latencia (p99 de 137 ms contra 299 de Laravel Go) y en el consumo con carga normal. A 50 requests por segundo sostenidos, Laravel Rust usa **4,2% de CPU**, Laravel Go 7,2% y Laravel PHP 52,4%.

Esta tabla vuelve a aparecer más adelante.

## Quiénes ya migraron
Todos estos casos están contados por las propias empresas. Hay algo que suele perderse en las noticias: Casi ninguna "migró todo a Rust". Lo que hicieron fue reescribir **un componente** concreto donde el lenguaje anterior les generaba problemas.

### Discord (2020): El garbage collector de Go
Este es el caso que inició la conversación. En [Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust), Jesse Howarth cuenta la historia del servicio Read States, que registra qué mensajes leíste en cada canal.

El servicio estaba escrito en Go 1.9.2 y tenía picos de latencia cada dos minutos. La causa: Go fuerza un garbage collection como mínimo cada 2 minutos aunque no haga falta, y ese GC tenía que recorrer una caché LRU enorme. Probaron Go 1.8, 1.9 y 1.10 sin mejoras.

Según el post, al reescribirlo en Rust mejoraron la latencia, el CPU y la memoria. También pudieron agrandar la caché a 8 millones de Read States, algo que en Go empeoraba el problema.

### Cloudflare (2022): Adiós NGINX
Cloudflare reemplazó su proxy basado en NGINX (escrito en C y extendido con Lua) por Pingora, escrito en Rust. En [How we built Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/) comparten los números:

- Pingora consume alrededor de un 70% menos de CPU y un 67% menos de memoria que el servicio anterior, con la misma carga de tráfico.
- Abre un tercio de las conexiones nuevas por segundo que abría el servicio anterior.
- Para un cliente grande, la reutilización de conexiones pasó de 87,1% a 99,92%, lo que significa 160 veces menos conexiones nuevas a su origen.
- Atiende más de un billón (trillion) de requests por día.

Vale la pena leer esto con calma. Cloudflare atribuye el ahorro a varios factores. Uno es que el código Rust corre de forma más eficiente que el Lua anterior. Otro es que la arquitectura nueva comparte conexiones entre threads, algo que el modelo de workers de NGINX no permitía. El lenguaje ayuda, pero no es la única razón.

En cuanto a por qué eligieron Rust y no C, Cloudflare explica que Rust puede hacer lo mismo que C de forma segura en memoria y sin sacrificar performance.

### Microsoft: De "no más C/C++" a "es un proyecto de investigación"
Microsoft es un buen ejemplo de cómo a veces se mezclan los anuncios con la realidad.

- **Septiembre de 2022.** Mark Russinovich, CTO de Azure, publicó que era momento de dejar de arrancar proyectos nuevos en C/C++ y usar Rust en los casos donde hace falta un lenguaje sin garbage collector ([The Register](https://www.theregister.com/2022/09/20/rust_microsoft_c/)).
- **Abril de 2023.** En BlueHat IL contaron que la interfaz gráfica Win32 GDI se estaba portando a Rust, con 36.000 líneas hasta ese momento y detrás de un feature flag. DWriteCore, el motor de tipografías, tenía unas 152.000 líneas de Rust ([The Register](https://www.theregister.com/2023/04/27/microsoft_windows_rust/)).
- **Diciembre de 2025.** Galen Hunt, Distinguished Engineer, escribió en LinkedIn que su objetivo era eliminar cada línea de C y C++ de Microsoft para 2030, con la meta de "1 ingeniero, 1 mes, 1 millón de líneas de código" usando IA. Unos días después editó el post para aclarar que Windows **no** se está reescribiendo en Rust con IA y que lo de su equipo es un proyecto de investigación ([The Register](https://www.theregister.com/2025/12/24/microsoft_rust_codebase_migration), [InfoWorld](https://www.infoworld.com/article/4111553/microsoft-is-not-rewriting-windows-in-rust.html)).

### OpenAI Codex CLI (2025): Un binario sin Node
En junio de 2025 OpenAI anunció que estaba reescribiendo Codex CLI, su agente de programación para la terminal, que hasta ese momento usaba React, TypeScript y Node. Según [InfoQ](https://www.infoq.com/news/2025/06/codex-cli-rust-native-rewrite), las razones fueron estas:

- Instalación sin dependencias. La versión anterior pedía Node v22+, algo que para muchos usuarios era una traba.
- Bindings de seguridad nativos. Ya usaban Rust para el sandboxing en Linux.
- Sin garbage collector en runtime, lo que se traduce en menos consumo de memoria.
- Un protocolo extensible para poder escribir extensiones en otros lenguajes.

La performance no aparece como primer motivo. El primero es la **distribución**, poder entregar un único binario que funcione sin instalar nada más.

### Android (2025): La métrica que importa
Este es probablemente el dato que mejor explica por qué los gobiernos y las grandes empresas se están moviendo. En [Rust in Android: move fast and fix things](https://blog.google/security/rust-in-android-move-fast-fix-things/) (13 de noviembre de 2025), Jeff Vander Stoep reporta lo siguiente:

- Las vulnerabilidades de seguridad de memoria bajaron por primera vez del **20% del total** de vulnerabilidades de Android.
- En C/C++ la densidad histórica ronda las 1.000 vulnerabilidades de memoria por millón de líneas. En Rust estiman **0,2 por millón**, más de 1000 veces menos. La estimación sale de unos 5 millones de líneas de Rust y un único caso que se detectó antes de salir.
- En cambios medianos y grandes, la tasa de rollback de Rust es **unas 4 veces menor** que la de C++.
- Los cambios en Rust pasan **un 25% menos de tiempo en code review** y necesitan un 20% menos de revisiones.

Los últimos dos puntos fueron los que más me sorprendieron. Rust no solo es más seguro, también hace que el equipo **avance más rápido**. Eso va en contra de la idea de que la seguridad siempre cuesta velocidad.

### El kernel de Linux (2025): Ya no es un experimento
Rust entró al kernel como un experimento. En diciembre de 2025, durante el Maintainers Summit, ese experimento se dio por terminado. [LWN](https://lwn.net/Articles/1049831/) lo resumió diciendo que Rust en el kernel ya no es experimental, que ahora es una parte central del kernel y que llegó para quedarse. Miguel Ojeda envió el parche "rust: conclude the Rust experiment".

### GitHub Copilot (2026): 800.000 líneas escritas por agentes
Este es el caso más reciente, y para mí el más revelador. En [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://github.blog/ai-and-ml/migrating-the-github-copilot-runtime-to-rust-using-copilot/) (septiembre de 2026), GitHub cuenta que reescribió el runtime de agentes de Copilot, que estaba en TypeScript sobre Node.js, en más de 800.000 líneas de Rust en producción repartidas en 128 pull requests. Además, la mayor parte de ese código la escribieron agentes de IA.

Estos son los resultados de su benchmark del SDK contra un servidor de prueba local (mide el overhead del runtime, no la latencia del modelo):

| Escenario | TypeScript | Rust (otro proceso) | Rust (mismo proceso) |
|---|---|---|---|
| Cliente + sesión + un turno | 5,25 s | 1,33 s | 292 ms |
| 10 clientes concurrentes | 12,34 s | 4,18 s | 742 ms |
| Ciclos de vida por segundo | 7,55 | 57,45 | 120,0 |
| Pico de memoria (10 clientes) | 1.383 MB | 247 MB | 126 MB |

Ellos mismos aclaran algo que conviene tener presente: Esto no quiere decir que todo programa grande en TypeScript deba pasar a Rust.

## Por qué ahora
Rust existe desde 2015, así que vale preguntarse por qué esta ola se da justo ahora. Hay varias razones que empujan en la misma dirección.

**1. Seguridad de memoria, ahora con presión del Estado.** Los datos de Android muestran el tamaño del problema. En C y C++, los errores de manejo de memoria (buffer overflows, use-after-free) representaban más del 20% de las vulnerabilidades, y Rust los reduce en tres órdenes de magnitud. La CISA de Estados Unidos, en su guía [Product Security Bad Practices](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices), recomienda que los fabricantes de software publiquen una hoja de ruta de seguridad de memoria antes de fines de 2025. No es una ley, pero cuando una agencia de ciberseguridad pone una fecha, los clientes empiezan a preguntar ([guía de memory safe roadmaps](https://www.cisa.gov/case-memory-safe-roadmaps)).

**2. Sin garbage collector no hay pausas.** Es el problema que tenía Discord. Un GC funciona bien hasta que hay una estructura enorme en memoria y una latencia que cuidar.

**3. El costo de la infraestructura.** 70% menos CPU en Cloudflare, 4,2% contra 52,4% en Laravel, 126 MB contra 1.383 MB en GitHub. A gran escala, eso es mucha plata.

**4. Distribución.** Un binario estático, sin runtime y sin tener que instalar Node 22 primero. Es lo que buscaba Codex.

**5. Los agentes de IA bajaron el costo de reescribir.** Este es el factor más nuevo. Antes, reescribir un sistema grande en otro lenguaje era un proyecto de años que pocas empresas podían justificar. GitHub lo hizo con agentes escribiendo la mayor parte del código, y la meta de Microsoft es "un ingeniero, un mes, un millón de líneas". Además, el compilador de Rust es estricto. Si el agente escribe algo inseguro no compila, y ese feedback inmediato es justo lo que un agente necesita para corregirse. Ya hablé de cómo las herramientas se están adaptando a los agentes en el post de [tgrep](/blog/tgrep).

**6. Madurez.** Cuando Linux y Android lo usan en producción, deja de ser una apuesta. En la [State of Rust Survey 2025](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results), que juntó 7.156 respuestas en su décima edición, también comentan que se confirma la tendencia de organizaciones que buscan contratar más desarrolladores de Rust.

## Qué ofrece Rust que no ofrecen los demás
La propuesta de Rust se puede resumir así: **La performance de C con la seguridad de un lenguaje con garbage collector, pero sin garbage collector**. Lo logra con tres ideas:

- **Ownership:** Cada valor tiene un único dueño. Cuando el dueño sale de scope, la memoria se libera. No hay `free` manual ni GC.
- **Borrow checker:** Podés prestar un valor, pero el compilador verifica que nunca haya al mismo tiempo una referencia mutable y otras referencias al mismo dato. Así se eliminan en tiempo de compilación los use-after-free y los data races.
- **Sin `null` ni excepciones:** La ausencia de valor es un `Option` y los errores son un `Result`. El compilador te obliga a manejar los dos casos o a indicar explícitamente que no te interesa, con `unwrap` (que vuelve a aparecer más adelante).

Una comparación general:

| | Rust | C / C++ | Go | Java / Kotlin | TypeScript / Node | PHP / Python |
|---|---|---|---|---|---|---|
| **Memoria** | Ownership, sin GC | Manual | GC | GC | GC | GC / ref counting |
| **Seguridad de memoria** | Garantizada (fuera de `unsafe`) | No | Sí | Sí | Sí | Sí |
| **Data races** | Error de compilación | Posibles | Posibles (detector en runtime) | Posibles | Un hilo por defecto | Depende del runtime |
| **Pausas de GC** | No | No | Sí, cortas | Sí | Sí | Sí |
| **Deploy** | Un binario | Un binario | Un binario | JVM | Node | Intérprete |
| **Curva de aprendizaje** | Alta | Alta | Baja | Media | Baja | Baja |
| **Tiempo de compilación** | Lento | Lento | Muy rápido | Medio | No aplica | No aplica |

Go aparece como la competencia más directa, y tiene sentido, ya que también compila a un binario y también es rápido. La diferencia está en dos filas: Go tiene GC y no detecta data races al compilar.

## Lo que cuesta
Ahora vamos con la letra chica.

### Es difícil
El borrow checker es justamente lo que hace seguro a Rust, y también lo que más cuesta aprender. En la última encuesta oficial comentan que: "Concerns persist about the language becoming more and more complex". Es decir, sigue la preocupación de que el lenguaje se vuelva cada vez más complejo.

### Compila lento
En la misma encuesta, sobre los principales problemas de productividad, mencionan que: "Resource usage (slow compile times and storage usage) is still up there". Los tiempos de compilación y el espacio en disco siguen arriba en la lista. El benchmark de Laravel lo muestra en números. Un build en frío en Laravel Cloud tarda una mediana de **3 minutos y 1 segundo con Rust, contra 27 segundos con PHP**. Ese tiempo se paga en cada deploy y en cada corrida de CI.

### Go alcanza para muchos casos
Si volvemos a la tabla de Laravel, Beego hace 1.596 req/s contra 1.774 de Laravel Rust. Si el problema es que PHP, Python o Ruby no dan el throughput necesario, Go ya ofrece casi todo el salto, con una curva de aprendizaje mucho más corta y builds mucho más rápidos.

### TypeScript eligió Go, y tenía sus razones
Cuando Microsoft decidió reescribir el compilador de TypeScript en código nativo (lo conté en [TypeScript 7.0](/blog/typescript-7)), no eligió Rust. Ryan Cavanaugh lo explicó en la discusión [Why Go?](https://github.com/microsoft/typescript-go/discussions/411):

- Era un **port**, no una reescritura. Lo encararon como un port que mantiene el comportamiento existente, porque necesitaban que el compilador nuevo se comportara exactamente igual al anterior.
- El Go idiomático se parece mucho a los patrones de código que ya tenía TypeScript, así que podían traducirlo archivo por archivo.
- El garbage collector no era un problema. Según Cavanaugh, las desventajas de un GC no pesan demasiado en ese código.

Aun así, el resultado fue muy bueno. Según [el anuncio de Anders Hejlsberg](https://devblogs.microsoft.com/typescript/typescript-native-port/), compilar VS Code (1,5 millones de líneas) pasó de 77,8 s a 7,5 s, 10,4 veces más rápido, usando más o menos la mitad de memoria.

La conclusión que saco es que Rust obliga a pensar la memoria de otra forma. Si el código ya está diseñado alrededor de un GC y la idea es portarlo sin rediseñarlo, Rust probablemente no sea la mejor opción.

### Memory-safe no significa libre de bugs
El 18 de noviembre de 2025, Cloudflare tuvo lo que ellos mismos llamaron su peor caída desde 2019, con casi seis horas de fallas, de las 11:20 a las 17:06 UTC. El [postmortem](https://blog.cloudflare.com/18-november-2025-outage/) explica la cadena de eventos:

1. Un cambio de permisos en una base de ClickHouse hizo que una consulta devolviera filas duplicadas.
2. El archivo de features que usa el sistema de detección de bots duplicó su tamaño.
3. El proxy, escrito en Rust, tenía un límite de 200 features (usaban unas 60), y el archivo nuevo lo superaba.
4. El código devolvió un error, y ese error se manejó con `unwrap`. El resultado fue este panic: `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`.

Rust hizo lo que prometía. El `Result` obligaba a decidir qué hacer con el error, y la decisión fue `unwrap`, que ante un error hace que el programa se caiga (panic). Rust elimina una categoría entera de bugs, los de memoria, pero los errores de lógica siguen dependiendo de nosotros.

### Reescribir tiene su propio costo
Mientras se reescribe no se sacan features nuevas, y cualquier comportamiento no documentado del sistema anterior puede terminar en una regresión. Los agentes de IA abaratan la escritura del código, pero no el trabajo de verificar que el sistema nuevo haga lo mismo que el anterior.

## ¿Deberías migrar?
Mirando estos casos, hay un patrón que se repite. Rust tiene sentido cuando:

- **El GC genera problemas reales**, con picos de latencia medibles en p99 por pausas de GC (Discord).
- **La infraestructura es un costo importante** y un servicio concentra la mayor parte del consumo (Cloudflare, GitHub).
- **El código es crítico para la seguridad**, como parsers, red, sandboxes o sistemas operativos (Android, Linux).
- **Distribuís un binario** a usuarios que no deberían tener que instalar un runtime (Codex).

Probablemente no tenga tanto sentido cuando:

- El servicio es un CRUD que pasa la mayor parte del tiempo esperando a la base de datos.
- Lo que se necesita es un port fiel de un sistema diseñado alrededor de un GC (TypeScript).
- El equipo no tiene tiempo para aprender, y Go ya resuelve el 90% del problema.

Si decidís migrar, no hace falta hacerlo todo de golpe. Ninguno de estos casos lo hizo así, y las opciones intermedias son justamente las que usaron:

- **Reescribir un solo servicio**, el que más carga tiene (Discord con Read States).
- **Escribir solo el código nuevo en Rust** y dejar que el anterior se vaya reemplazando con el tiempo (la estrategia de Android, y lo que proponía Russinovich en 2022).
- **Reemplazar un componente de infraestructura** sin tocar el resto (Cloudflare con el proxy).

## Conclusión
La fiebre de Rust no es solo una moda. Es el resultado de tres cosas que coincidieron en el tiempo: La presión por eliminar los bugs de memoria, el costo de la infraestructura y los agentes de IA, que hicieron que reescribir dejara de ser un proyecto de años.

Al mismo tiempo, los mismos datos que explican esta ola también la ponen en perspectiva. En el benchmark de Laravel, Go queda a un 10% de Rust. TypeScript, uno de los ports más grandes de los últimos años, eligió Go a propósito. Cloudflare tuvo una caída por un `unwrap` en código Rust perfectamente memory-safe.

Por eso creo que la pregunta útil no es "¿por qué no Rust?", sino **"¿qué problema tengo?"**. Si el problema es el GC, la seguridad de memoria o el costo de la nube, Rust probablemente sea la mejor respuesta que existe hoy. Si es otra cosa, puede que el cambio que necesitás sea mucho más chico.

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
