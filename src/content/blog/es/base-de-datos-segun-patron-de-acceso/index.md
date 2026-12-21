---
title: '¿Qué base de datos uso? Depende de cómo la vas a leer'
summary: 'Elegir una base de datos por moda, por costumbre o porque "escala" es la forma más rápida de pelearte con ella en seis meses. La pregunta correcta es cómo vas a leer y escribir esos datos. B-trees contra LSM, filas contra columnas, cuándo brilla y cuándo duele cada familia, y por qué Discord, Uber, Notion y Figma llegaron a decisiones opuestas con el mismo problema.'
date: '2026-12-21'
draft: false
tags:
  - Backend
  - SystemDesign
  - Databases
  - Architecture
---

## Contenido
- [La escena](#la-escena)
- [Qué es un patrón de acceso](#qué-es-un-patrón-de-acceso)
- [Debajo de todo hay dos estructuras](#debajo-de-todo-hay-dos-estructuras)
- [Filas o columnas](#filas-o-columnas)
- [Patrón por patrón](#patrón-por-patrón)
- [Un sistema, varios patrones](#un-sistema-varios-patrones)
- [El costo de tener muchas bases](#el-costo-de-tener-muchas-bases)
- [Cómo lo hacen las grandes](#cómo-lo-hacen-las-grandes)
- [Lo que esto no resuelve](#lo-que-esto-no-resuelve)
- [Conclusión](#conclusión)

## La escena
Arranca un proyecto nuevo y alguien pregunta: "¿qué base usamos?". Las respuestas suelen ser tres:

- "Postgres, porque es lo que sabemos."
- "MongoDB, porque es flexible y escala."
- "DynamoDB, porque es serverless y no hay que administrar nada."

Seis meses después aparecen los problemas. El dashboard de ventas tarda 40 segundos en Postgres. En MongoDB, el reporte que cruza pedidos con productos y clientes se convirtió en tres queries y un join hecho a mano en el código. En DynamoDB, producto pidió un filtro nuevo y la única forma de responderlo es un `Scan` de la tabla entera.

Ninguna de esas bases es mala. Las tres son excelentes **para un tipo de acceso**, y nadie se preguntó cuál era el nuestro. "¿Qué base uso?" es la pregunta equivocada. La correcta es: **¿cómo voy a leer y escribir estos datos?**

## Qué es un patrón de acceso
El patrón de acceso es la forma en que tu aplicación toca los datos: qué pregunta, con qué frecuencia escribe y qué tan rápido necesita la respuesta. No es el modelo de datos: dos sistemas con las mismas tablas pueden tener patrones opuestos. Antes de mirar ninguna tecnología, conviene contestar esto:

| Pregunta | Ejemplos de respuesta |
|---|---|
| ¿Leés más de lo que escribís, o al revés? | Un catálogo: 1.000 lecturas por escritura. Telemetría: casi solo escrituras. |
| ¿Cómo buscás? | Por una clave exacta, por rango, con joins ad hoc, agregando millones de filas, por texto libre, por similitud. |
| ¿Sabés las queries de antemano? | Una API con 5 endpoints fijos, o un equipo de datos que inventa preguntas nuevas cada semana. |
| ¿Cuánto crece? | Miles de filas por mes, o miles por segundo. |
| ¿Qué latencia necesitás? | Milisegundos para el checkout, minutos para un reporte mensual. |
| ¿Qué pasa si leés un dato viejo? | Nada grave (un contador de likes), o un desastre (un saldo). |

Con eso contestado, la lista de candidatas se achica sola. Para entender **por qué**, hay que bajar un nivel.

## Debajo de todo hay dos estructuras
Casi todas las bases guardan los datos en disco con un **B-tree** o con un **LSM-tree**. Las dos estructuras tienen un costo; lo que cambia es dónde lo pagan.

![B-tree contra LSM-tree: qué optimiza cada uno y qué cuesta](/photos/db-btree-vs-lsm.svg)

**B-tree.** Los datos viven en páginas ordenadas, en un árbol balanceado. Para leer una clave bajás tres o cuatro niveles y listo. Para actualizar, buscás la página y la modificás **en el lugar**. Es lo que usan Postgres, MySQL (InnoDB) y SQL Server. Las lecturas, puntuales o por rango, son rápidas y predecibles. El costo está en las escrituras: cada una toca páginas en lugares distintos del disco (I/O aleatorio) y, con el tiempo, las páginas quedan a medio llenar.

**LSM-tree.** Las escrituras van a una estructura en memoria (la *memtable*) y a un log para no perderlas. Cuando la memtable se llena, se vuelca a disco como un archivo ordenado e inmutable (una *SSTable*). Un proceso de fondo, la *compaction*, va fusionando esos archivos en niveles. Es lo que usan Cassandra, ScyllaDB, RocksDB y Bigtable. Escribir es baratísimo: todo es secuencial. El costo se paga en las lecturas, que pueden tener que mirar la memtable y varios niveles hasta encontrar la versión más nueva de una clave, y en la compaction, que consume disco y CPU todo el tiempo.

Hay un resultado académico que formaliza esto: la **conjetura RUM** (Athanassoulis y otros, 2016). Una estructura de acceso a datos no puede optimizar a la vez el costo de **lectura** (*Read*), de **actualización** (*Update*) y de **memoria** (*Memory*): mejorar dos empeora el tercero. Por eso no hay bala de plata. No es falta de ingeniería, es una restricción del problema.

En la práctica: **con escrituras masivas, un LSM te da aire. Con lecturas y updates puntuales, un B-tree es difícil de superar.**

## Filas o columnas
La segunda decisión que viene "de fábrica" es cómo se ordenan los datos dentro del archivo: por filas o por columnas.

![La misma tabla guardada por filas y por columnas, frente a un SUM sobre una sola columna](/photos/db-row-vs-column.svg)

Una base **orientada a filas** guarda cada fila completa, una al lado de la otra. Es perfecta para un sistema transaccional (OLTP): "traeme el pedido 3", "actualizá el pedido 3". Una lectura y tenés todo.

Una base **orientada a columnas** guarda cada columna por separado. Para `SELECT SUM(amount) FROM orders` lee una sola columna, y como todos los valores son del mismo tipo y muchas veces se repiten, se comprime muy bien. En una tabla con 50 columnas y mil millones de filas, la diferencia entre leer una columna o leer las 50 es la diferencia entre segundos y minutos. Es el mundo analítico (OLAP): ClickHouse, BigQuery, Snowflake, DuckDB.

Para el otro caso, la ventaja se da vuelta: traer el pedido 3 completo significa buscar un valor en cada archivo, y actualizar una fila suelta en un formato comprimido es caro. Por eso las bases columnares prefieren inserts en lotes grandes y casi nada de updates.

Ese dashboard de 40 segundos de la escena no era un problema de Postgres. Era una consulta analítica corriendo sobre una estructura pensada para transacciones.

## Patrón por patrón
Con esas dos ideas, cada familia de bases se entiende como una combinación de decisiones. El mapa corto:

![Del patrón de acceso a la familia de base de datos](/photos/db-access-pattern-map.svg)

**Queries variadas, relaciones y transacciones → relacional.** Postgres o MySQL. Es la opción por defecto por una razón: no te obliga a conocer las queries de antemano. A una query nueva le alcanza con un índice nuevo, sin rediseñar nada. Tenés joins, constraints y transacciones, y la base defiende la integridad aunque el código tenga bugs (en [el post sobre ledgers](/blog/el-saldo-no-es-un-numero) lo usamos justamente para eso). **Duele** cuando las escrituras no entran en una sola máquina: escalar lecturas con réplicas es fácil, pero escalar escrituras significa shardear, y en la mayoría de los casos el sharding lo hacés vos.

**Siempre por una clave conocida → key-value.** Redis, DynamoDB. Si el acceso es "dame el carrito del usuario 42", no necesitás un optimizador de queries: necesitás latencia baja y predecible a cualquier escala. **Duele** cuando aparece una pregunta que no pasa por la clave. En DynamoDB, una `Query` necesita la partition key; para todo lo demás está el `Scan`, que lee la tabla entera, o un índice secundario que hay que planificar. Por eso en DynamoDB el diseño arranca al revés que en SQL: primero listás las queries y después modelás las tablas.

**Un agregado que se lee entero → documentos.** MongoDB, Firestore. Si tu unidad natural es "un pedido con sus ítems, la dirección y los descuentos", y casi siempre lo leés y escribís entero, un documento evita los joins y deja que cada pedido tenga campos distintos. **Duele** con las relaciones muchos a muchos. Si el nombre del producto vive copiado en miles de pedidos, cambiarlo es una migración. MongoDB tiene `$lookup` y transacciones multi-documento desde la versión 4.0, pero si tu modelo depende de ellas todo el tiempo, probablemente querías una base relacional.

**Escrituras masivas, lectura por partición → wide-column.** Cassandra, ScyllaDB. Son LSM distribuidos: escriben muchísimo, escalan agregando nodos y no tienen un único primario. El modelo es "una partición, ordenada adentro", como los mensajes de un canal por fecha. **Duele** todo lo que no pasa por la partition key: no hay joins y las queries ad hoc prácticamente no existen. Borrar tampoco es gratis. En un LSM, un borrado es un registro más (una *tombstone*) que las lecturas tienen que saltear hasta que la compaction lo limpie. Una tabla con muchos borrados se vuelve lenta de leer.

**Agregaciones sobre miles de millones de filas → columnar.** ClickHouse, BigQuery, Snowflake, DuckDB para análisis local. **Duele** usarla como base transaccional: actualizar una fila, borrar un usuario o hacer mil inserts de una fila por segundo son cosas para las que no fue diseñada. El patrón sano es escribir en la base transaccional y copiar a la columnar.

**Datos ordenados por tiempo, con retención → series temporales.** TimescaleDB (sobre Postgres), Prometheus, InfluxDB. Casi todo es *append*, las consultas son por ventana de tiempo y los datos viejos se resumen (*downsampling*) o se borran por bloques enteros. **Duele** la cardinalidad. En Prometheus, cada combinación única de labels es una serie nueva. Ponerle `user_id` como label a una métrica puede convertir diez series en diez millones.

**Texto libre y relevancia → búsqueda.** Elasticsearch, OpenSearch. Un índice invertido responde "productos que mencionan *zapatilla running impermeable*, ordenados por relevancia y con facetas por marca" mucho mejor que un `LIKE '%...%'`. **Duele** si la tratás como fuente de verdad. La búsqueda es *near real-time*: lo que escribís aparece después del próximo *refresh* (por defecto, un segundo), y cambiar el mapeo de un campo suele significar reindexar todo. Es una copia derivada, y se trata como tal.

**Recorridos de muchos saltos → grafos.** Neo4j. "Amigos de amigos que compraron esto", "qué cuentas están conectadas con esta cuenta fraudulenta en cinco pasos o menos". Cuando la profundidad es variable, un grafo recorre relaciones sin pagar un join por salto. Pero si tus consultas son de uno o dos saltos, Postgres con una CTE recursiva alcanza y te ahorrás una base entera.

**"Lo más parecido a esto" → vectorial.** pgvector, Qdrant y similares, para búsqueda semántica con embeddings. Misma pregunta de siempre: si tu volumen entra en Postgres, pgvector te evita sumar otra pieza.

## Un sistema, varios patrones
Ahora la parte que más se olvida: **un producto no tiene un patrón de acceso, tiene muchos.** En un e-commerce, el carrito se lee por clave y se puede perder, los pedidos y los pagos necesitan transacciones, el catálogo se busca por texto libre y las métricas agregan todo el histórico.

![Un e-commerce con una fuente de verdad en Postgres y copias derivadas por CDC](/photos/db-polyglot-ecommerce.svg)

Hay **una fuente de verdad**, y las demás bases son **derivadas**: se alimentan de ella con CDC (*change data capture*, leer el log de cambios de la base) o con un outbox, no con la aplicación escribiendo en tres lugares a la vez. Una copia derivada tiene una propiedad muy valiosa: si se rompe, se reconstruye desde la fuente. Si Elasticsearch queda inconsistente, reindexás. Si Postgres pierde datos, no hay de dónde reconstruir.

Redis es la excepción, y está bien: si se pierde un carrito, no se pierde plata.

## El costo de tener muchas bases
La tentación ahora es usar la base perfecta para cada patrón. No lo hagas, al menos no de entrada. Cada base nueva trae:

- **Operación.** Backups, restores probados, upgrades, monitoreo, alertas, capacidad. Y alguien de guardia que sepa qué hacer cuando se cae a las 3 de la mañana.
- **Consistencia entre bases.** Apenas un dato vive en dos lugares, aparece la pregunta de qué pasa cuando uno se actualiza y el otro no. Es el problema del *dual write*, y no tiene arreglo gratis.
- **Conocimiento.** Las tombstones de Cassandra, la cardinalidad de Prometheus o el `VACUUM` de Postgres no se aprenden leyendo la documentación, se aprenden en incidentes.

Dan McKinley lo resumió en [Choose Boring Technology](https://mcfunley.com/choose-boring-technology): cada empresa tiene *"unos tres tokens de innovación"* para gastar. Una base nueva es uno de ellos. Gastalo donde el patrón lo pide, no donde la tecnología es interesante.

Y antes de sumar una base, mirá cuánto cubre la que ya tenés. Postgres, con sus extensiones, tiene JSONB, full-text search con `tsvector`, pgvector, TimescaleDB y particionado nativo. No es tan bueno como la base especializada en cada cosa, pero muchas veces es **suficientemente bueno**, con una sola base que operar.

La regla que uso: **arrancá con una base y sumá otra cuando un patrón concreto la justifique con números.** "Este reporte tarda 40 segundos y lo abren 200 personas por día" es un número. "Mongo escala mejor" no lo es.

## Cómo lo hacen las grandes
Empresas con problemas parecidos que llegaron a respuestas distintas:

| Empresa | Qué hicieron | Por qué |
|---|---|---|
| **Amazon** | Construyeron DynamoDB | La mayoría de sus consultas eran por clave primaria: pagaban por un motor relacional que no aprovechaban. |
| **Discord** | MongoDB → Cassandra → ScyllaDB | Su consulta principal es "los últimos mensajes de un canal", y diseñaron todo alrededor de esa lectura. |
| **Uber** | Dejaron Postgres por MySQL | Hacían muchísimos updates sobre tablas con muchos índices, y eso choca con cómo Postgres versiona las filas. |
| **Notion** | Shardearon Postgres | Casi todo lo que se lee vive dentro de un workspace, así que partieron los datos por workspace. |
| **Figma** | Se quedaron en Postgres y lo particionaron | Su modelo es muy relacional, y migrar a otra base era más riesgoso que escalar la que ya conocían. |

Uber y Figma chocaron con el mismo límite y eligieron caminos opuestos. Las dos decisiones tenían sentido para su patrón de acceso y para su equipo.

**Para leer más:** [A Decade of Dynamo](https://www.allthingsdistributed.com/2017/10/a-decade-of-dynamo.html) · Discord: [billions of messages](https://discord.com/blog/how-discord-stores-billions-of-messages) y [trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages) · [Uber: Postgres a MySQL](https://www.uber.com/en-US/blog/postgres-to-mysql-migration/) · [Notion: sharding Postgres](https://www.notion.com/blog/sharding-postgres-at-notion) · [Figma: escalar Postgres](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)

## Lo que esto no resuelve
- **Los patrones cambian.** El producto de hoy no es el de dentro de dos años. Una base relacional bien modelada es la que mejor se adapta a preguntas que todavía no existen.
- **Migrar cuesta caro.** Discord, Notion y Figma necesitaron meses de trabajo y migraciones en vivo, sin cortar el servicio.
- **Los benchmarks no son tu carga.** El del vendor usa su patrón favorito. La única prueba que vale es con tus queries, tu volumen y tus claves calientes.
- **El equipo también es un requisito.** Una base que tu equipo sabe operar le gana a una teóricamente superior que nadie entiende cuando se rompe.
- **Sincronizar varias bases es otro problema.** CDC, outbox y sagas son un tema aparte.

## Conclusión
No hay bala de plata, y no porque falten bases buenas: cada estructura optimiza algo a costa de otra cosa.

Antes de elegir, contestá:

- **¿Leés más de lo que escribís, o al revés?** Eso te acerca a un B-tree o a un LSM.
- **¿Traés filas enteras o agregás columnas?** OLTP u OLAP.
- **¿Conocés las queries de antemano?** Si no, una base relacional te deja flexibilidad. Si sí, una key-value o una wide-column te dan escala.
- **¿Cuál es la fuente de verdad y qué es derivado?** Las copias derivadas se pueden reconstruir. La fuente, no.
- **¿Lo podés resolver con la base que ya tenés?** Muchas veces sí.

La próxima vez que alguien pregunte "¿qué base usamos?", devolvele otra pregunta: **¿cómo la vamos a leer?**

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
