---
title: "Your Debezium slot survived one failover. Will it survive two?"
date: 2026-12-30
draft: false
image:
    url: elephant-herd.jpg
    attribution: Photo by Rohit Varma, <a href="https://creativecommons.org/licenses/by-sa/3.0">CC BY-SA 3.0</a>, via <a href="https://commons.wikimedia.org/wiki/File:Elephant_Herd_(118518279).jpeg">Wikimedia Commons</a>
authors:
 - mohiadeen-ameer
tags:
 - blog
 - postgresql
 - debezium
 - logical replication
 - high availability
summary: I failed a CloudNativePG cluster over from A to B and back to A with Debezium attached. Going back too soon lost the replication slot every time. Here is the check to run first, and how to recover.
---

Not always. If you go back to the original primary too soon, the slot is gone,
and Debezium stops. With one non-default Debezium setting it does something
worse: it keeps running and skips the changes it missed.

I ran this on a three-instance cluster, and one query tells you whether it is
safe to go back.

## What happens to the slot

With
[logical decoding slot synchronization](https://cloudnative-pg.io/docs/1.31/replication/#logical-decoding-slot-synchronization)
enabled, every replica holds a copy of Debezium's slot, so a promoted replica
can carry on where the old primary stopped.

The old primary is the special case. It still has the slot it created itself,
and PostgreSQL will not synchronize over that one. CloudNativePG 1.31 drops it,
and PostgreSQL creates a synchronized copy in its place. That copy starts as
*temporary*. It becomes permanent only after Debezium has consumed enough from
the new primary, and a promotion discards temporary slots.

![State of the slot on each instance, step by step](slot-states.svg)

The CloudNativePG documentation describes this, and Adrien Obernesser covers the
temporary state in
[a good article on Patroni](https://www.dbi-services.com/blog/surviving-a-patroni-failover-with-logical-replication/).
I wanted to see what Debezium does when you hit it, and how to get out.

## What I ran

I used CloudNativePG 1.31.0, PostgreSQL 19.0 and Debezium 3.8.0 on Kafka Connect,
running on a local kind cluster. A writer inserted 20 numbered rows per second
throughout, so I could count exactly which rows reached Kafka. Replication was
asynchronous. The connector had `slot.failover=true`, and every run started with
a new cluster and a new slot, created on A.

The table shows the slot and the Debezium task after the second promotion, and how
many rows never reached Kafka.

| Scenario | Runs&ensp; | Slot&ensp; | Debezium&ensp; | Missing rows |
|---|---|---|---|---|
| A → B → A, Debezium stopped | 3 | lost | failed | 3,398 to 3,468 |
| Same, but A crashed first | 3 | lost | failed | 3,342 to 3,452 |
| A → B → A, Debezium **never stopped** | 3 | lost | failed | 1,996 to 2,176 |
| A → B → A, `trust_slot` | 3 | lost | **running** | **2,150 to 2,321** |
| A → B → A, `trust_greater_lsn` | 2 | lost | **running** | **2,128 to 2,159** |
| A → B, Debezium catches up, → A | 3 | kept | running | 0 |
| A → B → C | 3 | kept | running | 0 |

Every run of a scenario gave the same outcome. A single failover was fine: with
synchronization on, I crashed A once and lost nothing.

The third row matters most to me. I had assumed this needed a maintenance window with
Debezium switched off. It does not: going back as soon as the cluster was healthy
was enough.

## Stopping is the good outcome

With default settings, the task fails with this error:

```text
The connector is trying to read change stream starting at [...], but this is no
longer available on the server. Reconfigure the connector to use a snapshot mode
when needed.
```

Nothing is lost from PostgreSQL, and you know there is a problem, provided you
monitor the right thing. In every one of these runs the *connector* still
reported `RUNNING`. Only the *task* was `FAILED`, so alert on task state.

Now the other case. `offset.mismatch.strategy` defaults to `no_validation`. If you
set it to `trust_slot` or `trust_greater_lsn`, Debezium does not check at startup
that the slot is still there. It created a new one and streamed from that point.
The rows written in between never reached Kafka, and I found no warning or error
about it, only an `INFO` line saying it was creating a replication slot.

Debezium's documentation suggests these two values together with
`lsn.flush.mode=connector_and_driver`, and it does ask you to double-check that
your slots survive a failover. This is a case where they do not.

## Before you go back to A

Run this on the instance you are about to promote, not on the primary:

```shell
kubectl exec pg-1 -c postgres -- psql -x -c "
  SELECT slot_name, temporary, synced, invalidation_reason,
         slotsync_skip_reason, confirmed_flush_lsn
  FROM pg_replication_slots WHERE failover"
```

Go ahead only if:

- the slot is listed;
- `temporary` is `f` and `synced` is `t`;
- `invalidation_reason` and `slotsync_skip_reason` are empty (the second column
  is new in PostgreSQL 19; I saw `wal_or_rows_removed` while it was not ready);
- Debezium is running, and `confirmed_flush_lsn` moves when you run it again.

Do not replace the check with a fixed wait. In my runs the slot became permanent
about 140 seconds after Debezium reconnected. Kafka Connect commits offsets every
60 seconds by default and PostgreSQL retried at most every 30, so yours will differ.
If Debezium is down, it stays temporary.

If you cannot wait, promote the third instance. C never owned the slot, so its
copy was already permanent.

Once A's copy is permanent, it stays that way: a second round trip with Debezium
stopped lost nothing in two runs. If the slot is ever recreated, you start again.

## If you already lost it

I tested two ways back, three times each. Both delivered every row still in the table.

- **Snapshot again.** Set `snapshot.mode=when_needed`. Debezium re-reads the
  table, then streams.
- **Stream first, fill in later.** Set `offset.mismatch.strategy=trust_slot` on
  purpose, then request an
  [incremental snapshot](https://debezium.io/documentation/reference/stable/connectors/postgresql.html#postgresql-incremental-snapshots).
  New changes flow immediately while the old rows are re-read in chunks. Set the
  strategy back afterwards.

My table had about 5,000 rows, so both took seconds. Yours will not. Whichever you
choose:

- **Consumers see rows again.** I counted about 2,700 to 3,100 repeats per run.
  Upsert by key.
- **Deletes are not recovered.** I deleted 50 rows during the outage, and all 50
  were still present downstream. Reconcile them yourself.
- **You are exposed again.** The new slot was created on A. A minute later, the
  copies on B and C were still temporary in five of my six runs. Run the check
  before the next failover.

## Limits

This was a small lab with one table, light load and pinned versions, not a
production system. I did not test other PostgreSQL versions, synchronous
replication, or large tables.

The scripts, raw output and every run, including the ones I had to discard, are in
[the repository](https://github.com/mohiadeen-ameer/cnpg-double-failover). If you
get a different result, I would like to know.
