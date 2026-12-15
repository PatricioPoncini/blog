---
title: 'El saldo no es un número: cómo se guarda la plata en sistemas de verdad'
summary: 'Un campo `balance` que se actualiza con cada pago funciona en la demo, pero no puede explicar de dónde salió un número, corregir un error sin borrar la historia ni cuadrar contra el banco. Ledgers de doble entrada, entries inmutables, cuentas de clearing y conciliación: cómo lo resuelven Stripe, Square y Uber, con el esquema en Postgres para armarlo vos.'
date: '2026-12-15'
draft: false
tags:
  - Backend
  - SystemDesign
  - Fintech
  - Databases
  - PostgreSQL
---

## Contenido
- [La escena](#la-escena)
- [Qué se rompe con un campo balance](#qué-se-rompe-con-un-campo-balance)
- [Una idea de 500 años](#una-idea-de-500-años)
- [Débitos y créditos sin dolor](#débitos-y-créditos-sin-dolor)
- [El modelo de datos](#el-modelo-de-datos)
- [Un pago, de punta a punta](#un-pago-de-punta-a-punta)
- [Escribir en el ledger](#escribir-en-el-ledger)
- [Los errores no se borran, se revierten](#los-errores-no-se-borran-se-revierten)
- [¿Y el saldo entonces?](#y-el-saldo-entonces)
- [La plata no es un float](#la-plata-no-es-un-float)
- [Conciliación: el ledger contra el mundo](#conciliación-el-ledger-contra-el-mundo)
- [Cómo lo hacen las grandes](#cómo-lo-hacen-las-grandes)
- [Lo que esto no resuelve](#lo-que-esto-no-resuelve)
- [Conclusión](#conclusión)

## La escena
Casi todos arrancamos igual. Una tabla de usuarios, una columna `balance`, y cada vez que alguien paga:

```sql
UPDATE users SET balance = balance - 1800 WHERE id = 42;
```

Funciona. Pasa los tests, pasa la demo y, en un sistema con pocos usuarios donde nadie audita los números, puede andar bien un tiempo. El problema aparece cuando crece el volumen y alguien empieza a preguntar de dónde sale cada número.

En [Idempotencia en la práctica](/blog/idempotencia-en-la-practica) cerré con una frase: *el procesador protege la plata del cliente, pero no tu contabilidad*. Este post es sobre esa segunda parte. No sobre cómo evitar cobrar dos veces, sino sobre **cómo guardar la plata** para que, cuando algo salga mal (y algo va a salir mal), puedas saber qué pasó, corregirlo y demostrarlo.

La respuesta de la industria no es nueva. Es la misma que usa cualquier contador desde hace siglos: un **ledger de doble entrada**. Lo que cambia es que en lugar de un libro de papel es una tabla de Postgres, o un servicio entero, como en Stripe, Square o Uber.

## Qué se rompe con un campo balance
El `UPDATE` de arriba tiene cinco problemas. Solo el primero es técnico.

**1. Carreras.** Si el código lee el saldo, calcula y después escribe, dos requests concurrentes leen el mismo valor y uno pisa al otro:

```ts
const user = await db.users.find(42)                        // balance: 5000
await db.users.update(42, { balance: user.balance - 1800 }) // otro request hizo lo mismo
```

Este se arregla con una línea: hacer la resta en SQL (`balance = balance - 1800`) o tomar un lock. Los otros cuatro no se arreglan tan fácil.

**2. No hay historia.** El soporte te pregunta por qué el usuario 42 tiene $3.200. La base sabe que tiene $3.200. No sabe por qué. Cada `UPDATE` pisó el valor anterior.

**3. Los bugs no dejan rastro.** Si un deploy con un bug sumó $900 de más a 3.000 usuarios, el número incorrecto se ve igual que uno correcto. No hay nada que comparar.

**4. No se puede conciliar.** El banco te manda un extracto con movimientos. Vos tenés un número por usuario. No hay forma de cruzar una cosa con la otra.

**5. No se puede mirar el pasado.** "¿Cuánto tenía este comercio el 1 de noviembre?" es una pregunta normal para un contador, un auditor o un cliente que reclama. Con un campo que se sobrescribe, la respuesta se perdió.

![Un campo que se sobrescribe contra una lista de movimientos que explica el mismo número](/photos/ledger-balance-field.svg)

La diferencia de fondo es esta: un campo `balance` guarda **un resultado**. Un ledger guarda **los hechos** que producen ese resultado. Y de los hechos siempre podés volver a calcular el resultado. Al revés, nunca.

## Una idea de 500 años
La partida doble se documentó en 1494, en un libro de matemática de Luca Pacioli. La idea entra en una oración:

> **Cada movimiento de plata sale de algún lado y entra en otro.**

Por eso cada operación se registra **al menos dos veces**: una en la cuenta de donde sale y otra en la cuenta adonde va. Si sumás todo lo que salió y todo lo que entró, tiene que dar **cero**. La plata no se crea ni se destruye: se mueve.

Esa regla, que parece un detalle contable, es lo que hace todo verificable. Si alguna vez la suma no da cero, hay un bug, y sabés exactamente en qué transacción.

La consecuencia que más cuesta al principio: **no todas las cuentas son usuarios**. Para que la suma cierre, también necesitás cuentas para:

- La plata que efectivamente tenés en el banco (`assets:bank`).
- La plata que te debe el procesador de tarjetas y todavía no llegó (`clearing:card`).
- Lo que le debés a cada comercio (`merchant:7`).
- Lo que ganaste en comisiones (`revenue:fees`).

Un pago no es "restarle al usuario". Es mover plata entre varias de estas cuentas en una sola operación que suma cero.

## Débitos y créditos sin dolor
Acá es donde la mayoría de los developers abandona, así que voy despacio.

Los contadores no dicen "más" y "menos". Dicen **débito** (debe) y **crédito** (haber). Y lo que confunde es que un débito no siempre "suma": depende del tipo de cuenta.

- Las cuentas de **lo que tenés** (el banco, lo que te deben) suben con un débito. Se llaman de saldo deudor.
- Las cuentas de **lo que debés o ganaste** (lo que le debés al comercio, tus comisiones) suben con un crédito. Se llaman de saldo acreedor.

Para el código hay un truco que usa, por ejemplo, Square en su ledger interno: **débito es positivo, crédito es negativo**. Con eso, la regla de la partida doble queda en algo que una base de datos sabe verificar:

```
SUM(amount) de cada transacción = 0
```

Y cada cuenta guarda de qué lado es "normal" (`normal_side`), para mostrar el saldo con el signo que un humano espera. Un pago de $100 a un comercio que nos deja $3 de comisión:

| Cuenta | Tipo | Entry (centavos) | Lo que significa |
|---|---|---:|---|
| `clearing:card` | deudora | +10.000 | el procesador nos debe $100 |
| `merchant:7` | acreedora | −9.700 | le debemos $97 al comercio |
| `revenue:fees` | acreedora | −300 | ganamos $3 |
| **Total** | | **0** | |

El comercio ve "tenés $97 disponibles", aunque en la tabla el número sea `−9.700`. El signo es para que la suma cierre, no para la pantalla.

## El modelo de datos
Tres tablas. Es la misma forma que describe Square para su servicio Books (`books`, `journal_entries`, `book_entries`), con otros nombres:

- **`accounts`**: las cuentas. Usuarios, comercios, el banco, las comisiones.
- **`transactions`**: cada operación de negocio. Un pago, una liquidación, un reembolso. Tiene la idempotency key.
- **`entries`**: las líneas de cada transacción. Una cuenta y un monto. **Esta es la fuente de verdad.**

```sql
CREATE TABLE accounts (
  id             BIGSERIAL PRIMARY KEY,
  code           TEXT    NOT NULL UNIQUE,  -- 'assets:bank', 'merchant:7', 'revenue:fees'
  currency       CHAR(3) NOT NULL,         -- 'ARS', 'USD'
  normal_side    TEXT    NOT NULL CHECK (normal_side IN ('debit', 'credit')),
  allow_negative BOOLEAN NOT NULL DEFAULT false
);

CREATE TABLE transactions (
  id              BIGSERIAL PRIMARY KEY,
  idempotency_key TEXT        NOT NULL UNIQUE,
  reference       TEXT        NOT NULL,   -- el pago, el payout, el reembolso
  description     TEXT        NOT NULL,
  reverses_id     BIGINT      REFERENCES transactions(id),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE entries (
  id             BIGSERIAL PRIMARY KEY,
  transaction_id BIGINT      NOT NULL REFERENCES transactions(id),
  account_id     BIGINT      NOT NULL REFERENCES accounts(id),
  amount         BIGINT      NOT NULL CHECK (amount <> 0),  -- centavos: + débito, − crédito
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Las reglas no pueden vivir solo en el código de la aplicación. Si mañana alguien escribe un script de migración, o un servicio nuevo inserta entries directo, la base tiene que frenarlo. Dos triggers.

**Toda transacción suma cero**, por moneda. Es un *constraint trigger* diferido: corre en el `COMMIT`, cuando ya están todas las entries de la transacción, no después de cada `INSERT`:

```sql
CREATE FUNCTION check_balanced() RETURNS trigger AS $$
BEGIN
  IF EXISTS (
    SELECT 1
      FROM entries e JOIN accounts a ON a.id = e.account_id
     WHERE e.transaction_id = NEW.transaction_id
     GROUP BY a.currency
    HAVING SUM(e.amount) <> 0
  ) THEN
    RAISE EXCEPTION 'transaction % does not balance', NEW.transaction_id;
  END IF;
  RETURN NULL;
END $$ LANGUAGE plpgsql;

CREATE CONSTRAINT TRIGGER entries_balanced
  AFTER INSERT ON entries
  DEFERRABLE INITIALLY DEFERRED
  FOR EACH ROW EXECUTE FUNCTION check_balanced();
```

**Lo escrito no se toca.** Ni `UPDATE` ni `DELETE`, nunca:

```sql
CREATE FUNCTION forbid_changes() RETURNS trigger AS $$
BEGIN
  RAISE EXCEPTION '% is append-only', TG_TABLE_NAME;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER entries_append_only
  BEFORE UPDATE OR DELETE ON entries
  FOR EACH ROW EXECUTE FUNCTION forbid_changes();

CREATE TRIGGER transactions_append_only
  BEFORE UPDATE OR DELETE ON transactions
  FOR EACH ROW EXECUTE FUNCTION forbid_changes();
```

Prefiero el trigger a un `REVOKE UPDATE, DELETE`: los permisos no aplican al dueño de la tabla, y el dueño suele ser el mismo usuario con el que corren las migraciones. Si querés, usá los dos.

Probé las dos reglas contra Postgres: una transacción que no cierra falla con `transaction 6 does not balance`, y un `UPDATE entries SET amount = 1` falla con `entries is append-only`. Square cuenta lo mismo de su ledger: *"no hay sentencias update para estas tablas, solo inserts"*.

![Esquema del ledger: transactions, entries, accounts y la caché de saldos](/photos/ledger-schema.svg)

## Un pago, de punta a punta
Con el modelo armado, un pago con tarjeta de $100 a un comercio que nos deja $3 de comisión no es una operación: son **tres**, en tres momentos distintos.

1. **Captura** (día 0). El procesador aprobó el cobro, pero la plata todavía no llegó. El procesador nos debe $100 (`clearing:card`), le debemos $97 al comercio y ganamos $3.
2. **Liquidación** (día 2). El procesador deposita los $100 en nuestro banco. La deuda del procesador se cancela: `clearing:card` vuelve a cero.
3. **Payout** (cuando toque). Le transferimos los $97 al comercio. Ya no le debemos nada.

![Las tres transacciones de un pago en cuentas T: clearing vuelve a cero y lo que queda en el banco es la comisión](/photos/ledger-payment-flow.svg)

*Los montos del diagrama están en centavos.*

Fijate en la última fila. Al final quedan **$3 en el banco** y **$3 en comisiones**. Lo que tenemos es exactamente lo que ganamos. Si alguna vez no coincide, hay plata que no sabemos explicar.

Y fijate en `clearing:card`. Es una cuenta "de paso": la plata entra cuando el procesador nos debe y sale cuando paga. En estado estable tiene que estar en cero. Stripe lo explica con una analogía de cañerías: la plata fluye por caños hacia reservorios, y los caños intermedios tienen que quedar vacíos. Uno que no se vacía es una pérdida. Volvemos a esto en la conciliación.

## Escribir en el ledger
Toda escritura pasa por una sola función. Valida que la transacción sume cero, la inserta con su idempotency key y actualiza los saldos, todo en la misma transacción de base de datos:

```ts
import type { Pool } from 'pg'

// amount en centavos: + es débito, − es crédito
export type Posting = { account: string; amount: bigint }

export async function postTransaction(
  pool: Pool,
  tx: { key: string; reference: string; description: string; reversesId?: string },
  postings: Posting[],
) {
  const total = postings.reduce((sum, p) => sum + p.amount, 0n)
  if (total !== 0n) throw new Error(`unbalanced transaction: ${total}`)

  const client = await pool.connect()
  try {
    await client.query('BEGIN')

    const inserted = await client.query(
      `INSERT INTO transactions (idempotency_key, reference, description, reverses_id)
       VALUES ($1, $2, $3, $4)
       ON CONFLICT (idempotency_key) DO NOTHING
       RETURNING id`,
      [tx.key, tx.reference, tx.description, tx.reversesId ?? null],
    )
    if (inserted.rowCount === 0) {
      await client.query('ROLLBACK')
      return { replayed: true as const }
    }
    const transactionId: string = inserted.rows[0].id

    // Siempre en el mismo orden: dos transacciones sobre las mismas cuentas no se bloquean en cruz.
    const ordered = [...postings].sort((a, b) => a.account.localeCompare(b.account))

    for (const p of ordered) {
      const updated = await client.query(
        `UPDATE account_balances b
            SET balance = b.balance + d.delta, version = b.version + 1
           FROM (SELECT id, allow_negative,
                        CASE normal_side WHEN 'debit' THEN $2::bigint ELSE -$2::bigint END AS delta
                   FROM accounts WHERE code = $1) d
          WHERE b.account_id = d.id
            AND (d.allow_negative OR b.balance + d.delta >= 0)
          RETURNING d.id`,
        [p.account, p.amount],
      )
      if (updated.rowCount === 0) {
        throw new Error(`insufficient funds or unknown account: ${p.account}`)
      }
      await client.query(
        `INSERT INTO entries (transaction_id, account_id, amount) VALUES ($1, $2, $3)`,
        [transactionId, updated.rows[0].id, p.amount],
      )
    }

    await client.query('COMMIT') // acá corre el trigger de suma cero
    return { replayed: false as const, transactionId }
  } catch (err) {
    await client.query('ROLLBACK')
    throw err
  } finally {
    client.release()
  }
}
```

Varias cosas de los posts anteriores aparecen acá sin que haga falta inventar nada nuevo:

- **La idempotency key vive en la misma transacción que el efecto.** Es la estrategia "Postgres transaccional" del [post anterior](/blog/idempotencia-en-la-practica#la-peor-ventana-cobrar-y-morirse): si el proceso se muere antes del `COMMIT`, no queda ni la key ni las entries. Si llega un duplicado, `ON CONFLICT DO NOTHING` lo convierte en un replay. Para producción, sumale la huella del request de ese post.
- **El chequeo de saldo es atómico.** El `UPDATE ... WHERE balance + delta >= 0` lee y escribe en una sola sentencia, con la fila bloqueada. No hay ventana entre "tiene plata" y "le descuento".
- **El orden fijo evita deadlocks.** Si una transacción bloquea A y después B, y otra bloquea B y después A, se traban. Ordenando las cuentas siempre igual, eso no pasa.

Corrí el flujo de la sección anterior con esta función: captura, liquidación y payout salen bien; reintentar la captura con la misma key devuelve `replayed: true`; y un segundo payout de $97 con otra key falla con `insufficient funds`, porque el banco no tiene esa plata.

## Los errores no se borran, se revierten
Si las entries no se pueden modificar, ¿qué pasa cuando cargaste algo mal?

Lo mismo que hace un contador con un asiento equivocado: **no lo tacha, lo revierte**. Escribís una transacción nueva con las mismas entries y el signo opuesto, que apunta a la original con `reverses_id`. Después escribís la correcta.

![Una captura con la comisión mal, su reversa y la captura corregida: nada se borra](/photos/ledger-reversal.svg)

El saldo final es el mismo que si nunca te hubieras equivocado. La diferencia es que **el error sigue ahí**, con fecha y hora, y la corrección también. Cuando un auditor (o vos, a las 3 de la mañana) pregunte qué pasó con ese pago, la respuesta está en la tabla.

Stripe lo dice en su post sobre Ledger: *"las transacciones publicadas en Ledger no se pueden borrar ni modificar"*; para corregir, revierten y reprocesan. Uber, en su retrospectiva de diez años de la plataforma de pagos: una orden escrita no se puede cambiar *"de ninguna forma"*; los ajustes se escriben como órdenes adicionales.

Un reembolso al cliente funciona igual: no es "deshacer" el pago, es una transacción nueva que mueve la plata en el otro sentido.

## ¿Y el saldo entonces?
Si las entries son la verdad, el saldo es una **consulta**:

```sql
SELECT -COALESCE(SUM(e.amount), 0) AS balance  -- negativo porque merchant es acreedora
  FROM entries e JOIN accounts a ON a.id = e.account_id
 WHERE a.code = 'merchant:7'
   AND e.created_at < '2026-11-01';
```

Ese `created_at < '2026-11-01'` es la pregunta que con un campo `balance` no se podía responder: el saldo a cualquier fecha del pasado, gratis.

El problema es que sumar todas las entries en cada lectura es O(n). Con una cuenta que tiene millones de movimientos no escala. Por eso los ledgers serios **sí guardan el saldo**, pero no como fuente de verdad sino como **caché**:

```sql
CREATE TABLE account_balances (
  account_id BIGINT PRIMARY KEY REFERENCES accounts(id),
  balance    BIGINT NOT NULL DEFAULT 0,  -- saldo "humano", según normal_side
  version    BIGINT NOT NULL DEFAULT 0
);
```

Las reglas para que esa caché no te mienta:

- **Se actualiza en la misma transacción que las entries.** Nunca después, nunca en otro proceso. Es lo que hace `postTransaction`.
- **Se puede reconstruir.** Si la borrás, la volvés a calcular desde `entries`. Si no podés reconstruirla, no es una caché: es otro campo `balance`.
- **Se verifica.** Una query compara la caché contra la suma real. Si devuelve filas, algo escribió saldo por fuera del ledger:

```sql
SELECT a.code, b.balance AS cached,
       CASE a.normal_side WHEN 'debit' THEN 1 ELSE -1 END * COALESCE(SUM(e.amount), 0) AS derived
  FROM accounts a
  JOIN account_balances b ON b.account_id = a.id
  LEFT JOIN entries e     ON e.account_id = a.id
 GROUP BY a.id, a.code, a.normal_side, b.balance
HAVING b.balance <> CASE a.normal_side WHEN 'debit' THEN 1 ELSE -1 END * COALESCE(SUM(e.amount), 0);
```

Modern Treasury describe exactamente esto en su serie sobre cómo escalar un ledger: el saldo de una cuenta siempre tiene que ser igual a la suma de sus entries, y para leerlo en O(1) mantienen una caché de saldos. El `version` sirve para lo mismo que en cualquier lock optimista: saber si el saldo que leíste sigue siendo el actual.

Hay un matiz más que vas a ver en cualquier home banking: **saldo contable y saldo disponible** no son lo mismo. Cuando una compra con tarjeta queda "pendiente", la plata todavía no se movió, pero ya no la podés gastar. [TigerBeetle](https://docs.tigerbeetle.com/coding/two-phase-transfers/), una base de datos hecha específicamente para débitos y créditos, lo modela con transferencias en dos fases: una transferencia *pending* reserva el monto en `debits_pending`/`credits_pending` sin tocar lo *posted*, y después se confirma (*post*), se cancela (*void*) o vence. Y, de nuevo, confirmar no modifica la transferencia original: crea una nueva.

## La plata no es un float
Esto merece su propia sección porque sigue pasando:

```js
0.1 + 0.2   // 0.30000000000000004
19.99 * 100 // 1998.9999999999998
```

Un `float` no puede representar exactamente la mayoría de los decimales. Un centavo de error por operación, en millones de operaciones, es un descuadre que nadie puede explicar.

Las reglas:

- **Montos como enteros en la unidad mínima.** $19,99 se guarda como `1999` centavos. Es lo que hace la API de Stripe, por ejemplo. En la tabla, `BIGINT`. En TypeScript, `bigint` si los montos pueden pasar de `Number.MAX_SAFE_INTEGER` (unos 9.000 billones de centavos), o `number` validando que sea entero.
- **Si necesitás más precisión** (tasas de interés, tipo de cambio), `NUMERIC` en la base y una librería decimal en el código. Nunca `float`/`double`.
- **La moneda va siempre pegada al monto.** `1999` no significa nada; `1999 ARS` sí. Por eso el trigger de suma cero agrupa por moneda: 100 dólares y −100 pesos no "suman cero".
- **No todas las monedas tienen dos decimales.** El yen no tiene, el dinar kuwaití tiene tres. La cantidad de decimales es un dato de la moneda, no una constante.

## Conciliación: el ledger contra el mundo
Todo lo anterior garantiza que el ledger sea **consistente consigo mismo**. Pero el ledger puede estar perfecto y aun así estar mal: si el procesador nunca te pagó un cobro, tu ledger dice que te deben $100 y en el banco no hay nada.

La **conciliación** es cruzar tu ledger contra una fuente externa (el extracto del banco, el reporte de liquidaciones del procesador) y explicar cada diferencia.

![Conciliación: pagos que coinciden, uno trabado en clearing y uno que no está en el ledger](/photos/ledger-reconciliation.svg)

Hay dos tipos de diferencia y las dos son importantes:

- **Está en el ledger y no en el extracto.** Un pago que entró a `clearing:card` y no salió. El procesador no lo liquidó, o lo liquidó y no lo registraste.
- **Está en el extracto y no en el ledger.** Plata que se movió y tu sistema no se enteró. Un webhook perdido, un bug, un contracargo.

Acá las cuentas de clearing muestran para qué sirven. Si cada pago entra y sale de clearing con el mismo `reference`, encontrar los trabados es una query:

```sql
SELECT t.reference, SUM(e.amount) AS stuck, MIN(e.created_at) AS since
  FROM entries e
  JOIN accounts a     ON a.id = e.account_id
  JOIN transactions t ON t.id = e.transaction_id
 WHERE a.code LIKE 'clearing:%'
 GROUP BY t.reference
HAVING SUM(e.amount) <> 0
   AND MIN(e.created_at) < now() - interval '3 days';
```

Stripe tiene una métrica para esto que se llama literalmente *clearing*: qué fracción del ledger queda en cero en estado estable. La pregunta que corren es *"encontrá las cuentas de clearing con saldo distinto de cero"*. Con eso, y una plataforma de calidad de datos encima, dicen explicar más del 99,9999% del movimiento de plata.

## Cómo lo hacen las grandes
Ninguna de estas ideas es mía. Es lo que publicaron empresas que mueven muchísima plata:

| Empresa | Qué construyó | Lo que me quedo |
|---|---|---|
| **Stripe** | [Ledger](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement), *"un log inmutable y auditable"* de todo su dato financiero | Doble entrada, cuentas de clearing que tienen que volver a cero, cinco mil millones de eventos por día |
| **Square** | [Books](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/), un servicio de contabilidad de doble entrada inmutable | `books`, `journal_entries`, `book_entries`; débito positivo y crédito negativo; solo inserts. Unos 20 TB sobre Spanner, mantenido por un equipo de tres personas |
| **Uber** | [Su plataforma de pagos](https://www.uber.com/blog/ubers-payments-platform), basada en *money orders* | Toda orden suma cero: *"nunca se puede crear ni destruir plata"*. Ajustes como órdenes nuevas. Saldos para más de 1.200 millones de entidades |
| **Modern Treasury** | [Ledgers](https://www.moderntreasury.com/journal/how-to-scale-a-ledger-part-i), un ledger como servicio | Saldo = suma de entries, con caché para leer en O(1). Su serie [Accounting for Developers](https://www.moderntreasury.com/journal/accounting-for-developers-part-i) es la mejor introducción que encontré |
| **TigerBeetle** | [Una base de datos](https://docs.tigerbeetle.com/coding/two-phase-transfers/) diseñada solo para débitos y créditos | Transferencias en dos fases: pending, post, void |

Un detalle del post de Uber que me gustó: el problema de la **cuenta caliente**. Hay entidades que reciben muchísimos movimientos (pensá en la cuenta de comisiones de la empresa) y la fila del saldo se convierte en un cuello de botella, porque cada escritura la bloquea. Lo resolvieron serializando las escrituras en lotes y cuentan una mejora de 10x en throughput para esas entidades. Con la `account_balances` de este post vas a chocar con el mismo problema antes de lo que pensás.

## Lo que esto no resuelve
- **No reemplaza a un contador.** El plan de cuentas, cómo se reconoce un ingreso, qué pide el regulador de tu país: eso no sale de un esquema de tres tablas. El ledger es la base para que esas preguntas tengan respuesta.
- **Cuentas calientes.** Un lock por fila de saldo no escala para una cuenta que recibe miles de escrituras por segundo. Hay que particionar la cuenta, escribir en lotes o no chequear saldo en esa cuenta.
- **Varias monedas.** Una conversión es una transacción con entries en dos monedas, que suma cero en cada una gracias a una cuenta intermedia de cambio. Las diferencias por tipo de cambio son un tema aparte.
- **Varios servicios.** Si el ledger vive en un servicio y los pagos en otro, volvés al problema de consistencia entre bases de datos. Eso es una [Saga](/blog/saga-pattern-orquestacion), y las compensaciones de una saga son, justamente, reversas.
- **Un ledger que nadie mira.** Las queries de clearing y de caché sirven si corren solas todos los días y alguien recibe la alerta.

## Conclusión
La diferencia entre un sistema que "guarda plata" y uno que **se puede auditar** no está en la tecnología. Está en unas pocas reglas:

- **El saldo se deriva.** Lo que guardás son los movimientos; el saldo es una suma, o una caché que se puede reconstruir y verificar.
- **Toda transacción suma cero.** La plata no aparece ni desaparece. Y la base lo verifica, no solo el código.
- **Lo escrito no se toca.** Los errores se corrigen con reversas, y la historia queda.
- **Enteros y moneda**, siempre juntos. Nunca `float`.
- **Las cuentas de clearing** convierten "¿se perdió plata?" en una query.
- **La conciliación** contra el banco es lo único que te dice si tu ledger coincide con el mundo.

En los posts de idempotencia la pregunta era "¿qué pasa si el mismo pago llega dos veces?". La de este es otra: dentro de seis meses, cuando alguien pregunte por qué un número es el que es, **¿vas a poder contestar?**

**¡Gracias por leer, nos vemos en la próxima entrega!** 👋
