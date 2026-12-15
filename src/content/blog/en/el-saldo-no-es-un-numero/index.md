---
title: 'A balance is not a number: how real systems store money'
summary: 'A `balance` field updated on every payment works in the demo, but it cannot explain where a number came from, fix a mistake without erasing history, or match the bank. Double-entry ledgers, immutable entries, clearing accounts and reconciliation: how Stripe, Square and Uber solve it, with the Postgres schema to build it yourself.'
date: '2026-12-15'
draft: false
tags:
  - Backend
  - SystemDesign
  - Fintech
  - Databases
  - PostgreSQL
---

## Contents
- [The scene](#the-scene)
- [What breaks with a balance field](#what-breaks-with-a-balance-field)
- [A 500-year-old idea](#a-500-year-old-idea)
- [Debits and credits without the pain](#debits-and-credits-without-the-pain)
- [The data model](#the-data-model)
- [One payment, end to end](#one-payment-end-to-end)
- [Writing to the ledger](#writing-to-the-ledger)
- [Mistakes are not deleted, they are reversed](#mistakes-are-not-deleted-they-are-reversed)
- [So what about the balance?](#so-what-about-the-balance)
- [Money is not a float](#money-is-not-a-float)
- [Reconciliation: the ledger against the world](#reconciliation-the-ledger-against-the-world)
- [How the big ones do it](#how-the-big-ones-do-it)
- [What this does not solve](#what-this-does-not-solve)
- [Conclusion](#conclusion)

## The scene
Almost all of us start the same way. A users table, a `balance` column, and every time someone pays:

```sql
UPDATE users SET balance = balance - 1800 WHERE id = 42;
```

It works. It passes the tests, it passes the demo, and in a system with few users where nobody audits the numbers, it can run fine for a while. The problem shows up when volume grows and someone starts asking where each number comes from.

In [Idempotency in practice](/en/blog/idempotencia-en-la-practica) I closed with one line: *the processor protects the customer's money, but not your accounting*. This post is about that second part. Not about how to avoid charging twice, but about **how to store money** so that when something goes wrong (and something will), you can tell what happened, fix it, and prove it.

The industry's answer is not new. It is the same one any accountant has used for centuries: a **double-entry ledger**. What changes is that instead of a paper book it is a Postgres table, or a whole service, as at Stripe, Square or Uber.

## What breaks with a balance field
The `UPDATE` above has five problems. Only the first one is technical.

**1. Races.** If the code reads the balance, computes, and then writes, two concurrent requests read the same value and one overwrites the other:

```ts
const user = await db.users.find(42)                        // balance: 5000
await db.users.update(42, { balance: user.balance - 1800 }) // another request did the same
```

This one is a one-line fix: do the subtraction in SQL (`balance = balance - 1800`) or take a lock. The other four are not that easy.

**2. There is no history.** Support asks why user 42 has $3,200. The database knows they have $3,200. It does not know why. Every `UPDATE` overwrote the previous value.

**3. Bugs leave no trace.** If a buggy deploy added $900 too much to 3,000 users, the wrong number looks exactly like a right one. There is nothing to compare against.

**4. You cannot reconcile.** The bank sends you a statement with movements. You have one number per user. There is no way to match one against the other.

**5. You cannot look at the past.** "How much did this merchant have on November 1st?" is a normal question for an accountant, an auditor or a customer with a complaint. With a field that gets overwritten, the answer is gone.

![A field that gets overwritten versus a list of movements that explains the same number](/photos/ledger-balance-field-en.svg)

The underlying difference is this: a `balance` field stores **a result**. A ledger stores **the facts** that produce that result. From the facts you can always recompute the result. The other way around, never.

## A 500-year-old idea
Double-entry bookkeeping was documented in 1494, in a mathematics book by Luca Pacioli. The idea fits in one sentence:

> **Every movement of money leaves somewhere and arrives somewhere else.**

That is why every operation is recorded **at least twice**: once in the account the money leaves and once in the account it goes to. If you add up everything that left and everything that arrived, it has to be **zero**. Money is not created or destroyed: it moves.

That rule, which looks like an accounting detail, is what makes everything verifiable. If the sum is ever not zero, there is a bug, and you know exactly which transaction has it.

The consequence that takes the longest to sink in: **not every account is a user**. For the sum to close, you also need accounts for:

- The money you actually have in the bank (`assets:bank`).
- The money the card processor owes you and has not arrived yet (`clearing:card`).
- What you owe each merchant (`merchant:7`).
- What you earned in fees (`revenue:fees`).

A payment is not "subtract from the user". It is moving money between several of these accounts in a single operation that sums to zero.

## Debits and credits without the pain
This is where most developers give up, so I will go slowly.

Accountants do not say "plus" and "minus". They say **debit** and **credit**. And the confusing part is that a debit does not always "add": it depends on the type of account.

- Accounts for **what you have** (the bank, what others owe you) go up with a debit. They are debit-normal.
- Accounts for **what you owe or earned** (what you owe the merchant, your fees) go up with a credit. They are credit-normal.

For code there is a trick that Square, for example, uses in its internal ledger: **debit is positive, credit is negative**. With that, the double-entry rule becomes something a database can check:

```
SUM(amount) of each transaction = 0
```

And each account stores which side is its "normal" one (`normal_side`), to show the balance with the sign a human expects. A $100 payment to a merchant that leaves us a $3 fee:

| Account | Type | Entry (cents) | What it means |
|---|---|---:|---|
| `clearing:card` | debit-normal | +10,000 | the processor owes us $100 |
| `merchant:7` | credit-normal | −9,700 | we owe the merchant $97 |
| `revenue:fees` | credit-normal | −300 | we earned $3 |
| **Total** | | **0** | |

The merchant sees "you have $97 available", even though the number in the table is `−9,700`. The sign is there so the sum closes, not for the screen.

## The data model
Three tables. It is the same shape Square describes for its Books service (`books`, `journal_entries`, `book_entries`), with different names:

- **`accounts`**: the accounts. Users, merchants, the bank, fees.
- **`transactions`**: each business operation. A payment, a settlement, a refund. It holds the idempotency key.
- **`entries`**: the lines of each transaction. An account and an amount. **This is the source of truth.**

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
  reference       TEXT        NOT NULL,   -- the payment, the payout, the refund
  description     TEXT        NOT NULL,
  reverses_id     BIGINT      REFERENCES transactions(id),
  created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE entries (
  id             BIGSERIAL PRIMARY KEY,
  transaction_id BIGINT      NOT NULL REFERENCES transactions(id),
  account_id     BIGINT      NOT NULL REFERENCES accounts(id),
  amount         BIGINT      NOT NULL CHECK (amount <> 0),  -- cents: + debit, − credit
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

The rules cannot live only in application code. If tomorrow someone writes a migration script, or a new service inserts entries directly, the database has to stop it. Two triggers.

**Every transaction sums to zero**, per currency. It is a deferred *constraint trigger*: it runs at `COMMIT`, when all of the transaction's entries are already there, not after each `INSERT`:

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

**What is written is never touched.** No `UPDATE`, no `DELETE`, ever:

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

I prefer the trigger to a `REVOKE UPDATE, DELETE`: permissions do not apply to the table owner, and the owner is usually the same user migrations run as. Use both if you like.

I tested both rules against Postgres: a transaction that does not balance fails with `transaction 6 does not balance`, and `UPDATE entries SET amount = 1` fails with `entries is append-only`. Square says the same about its ledger: *"there are no update statements for the tables presented on the diagram, only inserts."*

![Ledger schema: transactions, entries, accounts and the balance cache](/photos/ledger-schema-en.svg)

## One payment, end to end
With the model in place, a $100 card payment to a merchant that leaves us a $3 fee is not one operation: it is **three**, at three different moments.

1. **Capture** (day 0). The processor approved the charge, but the money has not arrived yet. The processor owes us $100 (`clearing:card`), we owe the merchant $97 and we earned $3.
2. **Settlement** (day 2). The processor deposits the $100 into our bank. The processor's debt is cancelled: `clearing:card` goes back to zero.
3. **Payout** (whenever it is due). We transfer the $97 to the merchant. We no longer owe them anything.

![The three transactions of a payment as T-accounts: clearing goes back to zero and what is left in the bank is the fee](/photos/ledger-payment-flow-en.svg)

*Amounts in the diagram are in cents.*

Look at the last row. At the end there is **$3 in the bank** and **$3 in fees**. What we have is exactly what we earned. If that ever does not match, there is money we cannot explain.

And look at `clearing:card`. It is a pass-through account: money enters when the processor owes us and leaves when it pays. At steady state it has to be at zero. Stripe explains it with a plumbing analogy: money flows through pipes into reservoirs, and the pipes in between should end up empty. One that does not empty is a leak. We will come back to this in reconciliation.

## Writing to the ledger
Every write goes through a single function. It checks that the transaction sums to zero, inserts it with its idempotency key and updates the balances, all in the same database transaction:

```ts
import type { Pool } from 'pg'

// amount in cents: + is debit, − is credit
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

    // Always in the same order: two transactions on the same accounts never lock each other crosswise.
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

    await client.query('COMMIT') // the zero-sum trigger runs here
    return { replayed: false as const, transactionId }
  } catch (err) {
    await client.query('ROLLBACK')
    throw err
  } finally {
    client.release()
  }
}
```

Several ideas from previous posts show up here without inventing anything new:

- **The idempotency key lives in the same transaction as the effect.** It is the "transactional Postgres" strategy from the [previous post](/en/blog/idempotencia-en-la-practica#the-worst-window-charge-then-die): if the process dies before `COMMIT`, neither the key nor the entries remain. If a duplicate arrives, `ON CONFLICT DO NOTHING` turns it into a replay. For production, add the request fingerprint from that post.
- **The balance check is atomic.** `UPDATE ... WHERE balance + delta >= 0` reads and writes in a single statement, with the row locked. There is no window between "has the money" and "take it".
- **The fixed order avoids deadlocks.** If one transaction locks A and then B, and another locks B and then A, they get stuck. Always sorting the accounts the same way prevents it.

I ran the flow from the previous section with this function: capture, settlement and payout succeed; retrying the capture with the same key returns `replayed: true`; and a second $97 payout with a different key fails with `insufficient funds`, because the bank does not have that money.

## Mistakes are not deleted, they are reversed
If entries cannot be modified, what happens when you recorded something wrong?

The same thing an accountant does with a wrong entry: **they do not cross it out, they reverse it**. You write a new transaction with the same entries and the opposite sign, pointing to the original with `reverses_id`. Then you write the correct one.

![A capture with the wrong fee, its reversal and the corrected capture: nothing is deleted](/photos/ledger-reversal-en.svg)

The final balance is the same as if you had never made the mistake. The difference is that **the mistake is still there**, with a date and time, and so is the correction. When an auditor (or you, at 3 a.m.) asks what happened to that payment, the answer is in the table.

Stripe says it in its post about Ledger: *"Transactions previously published into Ledger cannot be deleted or modified"*; to fix something, they revert and reprocess. Uber, in its ten-year retrospective of its payments platform: an order once written *"can't be changed in any shape or form"*; adjustments are written as additional orders.

A customer refund works the same way: it does not "undo" the payment, it is a new transaction that moves the money in the other direction.

## So what about the balance?
If entries are the truth, the balance is a **query**:

```sql
SELECT -COALESCE(SUM(e.amount), 0) AS balance  -- negated because merchant is credit-normal
  FROM entries e JOIN accounts a ON a.id = e.account_id
 WHERE a.code = 'merchant:7'
   AND e.created_at < '2026-11-01';
```

That `created_at < '2026-11-01'` is the question a `balance` field could not answer: the balance at any point in the past, for free.

The problem is that summing every entry on each read is O(n). For an account with millions of movements it does not scale. That is why serious ledgers **do store the balance**, not as the source of truth but as a **cache**:

```sql
CREATE TABLE account_balances (
  account_id BIGINT PRIMARY KEY REFERENCES accounts(id),
  balance    BIGINT NOT NULL DEFAULT 0,  -- "human" balance, according to normal_side
  version    BIGINT NOT NULL DEFAULT 0
);
```

The rules so that cache does not lie to you:

- **It is updated in the same transaction as the entries.** Never later, never in another process. That is what `postTransaction` does.
- **It can be rebuilt.** If you delete it, you recompute it from `entries`. If you cannot rebuild it, it is not a cache: it is another `balance` field.
- **It is verified.** A query compares the cache against the real sum. If it returns rows, something wrote a balance outside the ledger:

```sql
SELECT a.code, b.balance AS cached,
       CASE a.normal_side WHEN 'debit' THEN 1 ELSE -1 END * COALESCE(SUM(e.amount), 0) AS derived
  FROM accounts a
  JOIN account_balances b ON b.account_id = a.id
  LEFT JOIN entries e     ON e.account_id = a.id
 GROUP BY a.id, a.code, a.normal_side, b.balance
HAVING b.balance <> CASE a.normal_side WHEN 'debit' THEN 1 ELSE -1 END * COALESCE(SUM(e.amount), 0);
```

Modern Treasury describes exactly this in its series on scaling a ledger: an account's balance must always equal the sum of its entries, and to read it in O(1) they keep a balance cache. The `version` column serves the same purpose as in any optimistic lock: knowing whether the balance you read is still the current one.

There is one more nuance you will see in any banking app: **ledger balance and available balance** are not the same. When a card purchase is "pending", the money has not moved yet, but you can no longer spend it. [TigerBeetle](https://docs.tigerbeetle.com/coding/two-phase-transfers/), a database built specifically for debits and credits, models this with two-phase transfers: a *pending* transfer reserves the amount in `debits_pending`/`credits_pending` without touching the *posted* fields, and is later posted, voided, or expires. And, once again, posting does not modify the original transfer: it creates a new one.

## Money is not a float
This deserves its own section because it keeps happening:

```js
0.1 + 0.2   // 0.30000000000000004
19.99 * 100 // 1998.9999999999998
```

A `float` cannot exactly represent most decimals. One cent of error per operation, over millions of operations, is a mismatch nobody can explain.

The rules:

- **Amounts as integers in the minor unit.** $19.99 is stored as `1999` cents. That is what Stripe's API does, for example. In the table, `BIGINT`. In TypeScript, `bigint` if amounts can go past `Number.MAX_SAFE_INTEGER` (about 9 quadrillion cents), or `number` with a check that it is an integer.
- **If you need more precision** (interest rates, exchange rates), `NUMERIC` in the database and a decimal library in code. Never `float`/`double`.
- **The currency always travels with the amount.** `1999` means nothing; `1999 USD` does. That is why the zero-sum trigger groups by currency: 100 dollars and −100 pesos do not "sum to zero".
- **Not every currency has two decimals.** The yen has none, the Kuwaiti dinar has three. The number of decimals is a property of the currency, not a constant.

## Reconciliation: the ledger against the world
Everything above guarantees the ledger is **consistent with itself**. But the ledger can be perfect and still be wrong: if the processor never paid you for a charge, your ledger says you are owed $100 and the bank has nothing.

**Reconciliation** is matching your ledger against an external source (the bank statement, the processor's settlement report) and explaining every difference.

![Reconciliation: payments that match, one stuck in clearing and one missing from the ledger](/photos/ledger-reconciliation-en.svg)

There are two kinds of difference and both matter:

- **In the ledger but not in the statement.** A payment that entered `clearing:card` and never left. The processor did not settle it, or settled it and you did not record it.
- **In the statement but not in the ledger.** Money moved and your system never found out. A lost webhook, a bug, a chargeback.

This is where clearing accounts earn their keep. If every payment enters and leaves clearing with the same `reference`, finding the stuck ones is a query:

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

Stripe has a metric for this literally called *clearing*: the fraction of the ledger that is zeroed out at steady state. The question they run is *"find the clearing accounts with nonzero balance"*. With that, plus a data quality platform on top, they say they explain more than 99.9999% of money movement.

## How the big ones do it
None of these ideas are mine. They are what companies moving enormous amounts of money have published:

| Company | What they built | What I take away |
|---|---|---|
| **Stripe** | [Ledger](https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement), *"an immutable and auditable log"* of all their financial data | Double entry, clearing accounts that must return to zero, five billion events per day |
| **Square** | [Books](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/), an immutable double-entry accounting service | `books`, `journal_entries`, `book_entries`; debit positive and credit negative; inserts only. About 20 TB on Spanner, run by a team of three |
| **Uber** | [Its payments platform](https://www.uber.com/blog/ubers-payments-platform), built on *money orders* | Every order sums to zero: *"no money can ever be created or destroyed"*. Adjustments as new orders. Balances for more than 1.2 billion entities |
| **Modern Treasury** | [Ledgers](https://www.moderntreasury.com/journal/how-to-scale-a-ledger-part-i), a ledger as a service | Balance = sum of entries, with a cache for O(1) reads. Their [Accounting for Developers](https://www.moderntreasury.com/journal/accounting-for-developers-part-i) series is the best introduction I found |
| **TigerBeetle** | [A database](https://docs.tigerbeetle.com/coding/two-phase-transfers/) designed only for debits and credits | Two-phase transfers: pending, post, void |

One detail from Uber's post I liked: the **hot account** problem. Some entities get a huge number of movements (think of the company's fee account) and the balance row becomes a bottleneck, because every write locks it. They solved it by serializing writes in batches and report a 10x throughput improvement for those entities. With this post's `account_balances` you will hit the same problem sooner than you think.

## What this does not solve
- **It does not replace an accountant.** The chart of accounts, how revenue is recognized, what your country's regulator requires: that does not come out of a three-table schema. The ledger is the foundation that makes those questions answerable.
- **Hot accounts.** A per-row lock on the balance does not scale for an account receiving thousands of writes per second. You need to split the account, write in batches, or skip the balance check on that account.
- **Multiple currencies.** A conversion is a transaction with entries in two currencies that sums to zero in each one, thanks to an intermediate FX account. Exchange-rate gains and losses are a separate topic.
- **Multiple services.** If the ledger lives in one service and payments in another, you are back to consistency across databases. That is a [Saga](/en/blog/saga-pattern-orquestacion), and a saga's compensations are, precisely, reversals.
- **A ledger nobody looks at.** The clearing and cache queries only help if they run on their own every day and someone gets the alert.

## Conclusion
The difference between a system that "stores money" and one that **can be audited** is not in the technology. It is in a few rules:

- **The balance is derived.** What you store are the movements; the balance is a sum, or a cache that can be rebuilt and verified.
- **Every transaction sums to zero.** Money does not appear or disappear. And the database checks it, not just the code.
- **What is written is never touched.** Mistakes are fixed with reversals, and the history stays.
- **Integers and currency**, always together. Never `float`.
- **Clearing accounts** turn "did we lose money?" into a query.
- **Reconciliation** against the bank is the only thing that tells you whether your ledger matches the world.

In the idempotency posts the question was "what happens if the same payment arrives twice?". This one is different: six months from now, when someone asks why a number is what it is, **will you be able to answer?**

**Thanks for reading, see you in the next one!** 👋
