---
name: data-systems-checklist
description: "Design-review checklist for systems that store and move data. Use when choosing a database, adding replicas or shards, picking transaction isolation, designing queues, streams or batch jobs, planning schema changes, or reviewing a design for data-loss and consistency bugs."
---

# Data Systems Checklist

A short set of questions to ask before a data design ships. Each section gives the
question, the usual trap, and what to do. Use it as a review aid, not as a rulebook.

## 1. Is the load described in numbers?
- Write down the real load parameters: requests per second, read/write ratio, record size, fan-out per write.
- Report latency as percentiles (p50, p95, p99), never an average. One slow dependency per request makes the slow tail show up for most users.
- Trap: "it scales" with no figure attached.

## 2. Which data model fits the relationships?
- Mostly self-contained records read as a whole: documents.
- Many-to-many links and ad-hoc joins: relational.
- Everything links to everything and queries walk the links: graph.
- Trap: choosing a document store, then rebuilding joins by hand in application code.

## 3. Is this transactional or analytical work?
- Many small reads and writes by key: row-oriented store with indexes.
- Few huge scans over a few columns: column-oriented warehouse, fed by a pipeline.
- Trap: running heavy reports on the primary database that serves users.

## 4. Can old and new code coexist during a rollout?
- During a rolling deploy, new code reads old data and old code reads new data. Both must work.
- Add fields as optional. Never reuse or renumber a field. Remove only after no reader needs it.
- Use a schema-based format (Protobuf, Avro, Thrift, JSON Schema) over language-native serialization.

## 5. Replication: what does a reader see after a write?
- Default to one leader and followers. Add more writers only if you can state your conflict rule.
- Followers lag. Decide per screen: must a user see their own write at once? Must time never appear to go backwards on refresh? Route those reads to the leader or a fresh replica.
- Quorum setups: with n copies, writes to w and reads from r, you get overlap only when w + r > n. Even then, concurrent writes need a stated merge rule.
- Trap: "last write wins" with wall-clock timestamps silently drops data.

## 6. Sharding: how is data split?
- By key range: good for range scans, risks one hot shard (for example, a timestamp key).
- By hash of key: spreads evenly, loses range scans.
- Never use `hash(key) % number_of_nodes`; adding a node moves almost everything. Use many fixed partitions or splitting.
- Secondary indexes: local to a shard (cheap writes, queries hit all shards) or global (cheap reads, costly writes).
- Plan for one very hot key before launch.

## 7. Transactions: which anomaly can hurt you?
- Read the isolation level your database actually uses; names differ by vendor.
- Ladder from weakest: read committed, snapshot isolation, serializable.
- Typical bugs: lost update (two read-modify-write cycles), write skew (two transactions each check a rule, then both write), phantom rows.
- Fixes: atomic update statements, explicit row locks, unique constraints, serializable mode, or one-writer-per-key design.
- Trap: a check-then-insert such as "is the booking slot free?" under snapshot isolation.

## 8. Distributed calls: what if the answer never comes?
- A timeout alone cannot show whether the peer crashed, is busy, or only the reply got lost.
- Do not order events by wall clocks across machines. Use logical counters or a single sequencing point.
- A process can pause (garbage collection, VM stall) after taking a lock. Any lock or lease needs a fencing token the storage layer checks.
- Make operations idempotent: attach a request id and store it with the result.
- Separate safety (nothing bad ever happens) from liveness (something good eventually happens) in your design notes.

## 9. Do you really need strong consistency?
- Linearizable (behaves like one copy) costs latency and availability during network faults. Use it for locks, unique names, leader election.
- Causal ordering is often enough for feeds, comments and chat.
- Cross-service two-phase commit blocks if the coordinator dies. Prefer one owner of each fact, plus a retried, idempotent message.
- Never write your own consensus protocol; use etcd, ZooKeeper or a managed equivalent.

## 10. Batch jobs
- Treat inputs as read-only and write outputs as new datasets, so a failed run can simply rerun.
- Joins at scale: broadcast the small side, or partition both sides by the join key.
- Plan for skew: one key holding most rows stalls a whole job.

## 11. Streams and queues
- Log-style brokers keep ordered history you can replay. Classic queues delete on acknowledgement. Pick by whether you need replay.
- Ordering is per partition only. Put things that must stay in order under the same key.
- "Exactly once" in practice means at-least-once delivery plus idempotent handling, with state and offsets committed together.
- Late events: decide the window, and what happens to data arriving after it closes.

## 12. One source of truth, many derived copies
- Name the system of record for every fact. Caches, search indexes and reports are derived and must be rebuildable from it.
- Feed derived stores from the record's change log, not by writing to both in application code. Dual writes drift apart.
- Check integrity end to end with reconciliation jobs. A passing health check on each box does not prove the data is correct.
- Timeliness may lag; integrity must not.

## Quick review prompts
1. What is the system of record, and how do I rebuild everything else from it?
2. What happens on a retry, a duplicate, a reorder, a long pause?
3. Which two transactions, running together, break a business rule?
4. What is the hot key, the hot shard, the slow dependency?
5. Can the previous release read what this release writes?

## Further reading
This checklist is original shorthand. For the full reasoning behind these topics, read
*Designing Data-Intensive Applications* by Martin Kleppmann (O'Reilly). Buy the book.
