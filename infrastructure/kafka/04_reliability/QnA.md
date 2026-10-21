# Kafka Reliability: Questions and Answers

**Q1: What is the safe production configuration for Kafka to prevent data loss? Explain each setting.**

Zero-data-loss durability requires coordinated broker, producer, and consumer configurations because weakening any single layer voids the others.
On the **broker/topic**, configure `replication.factor=3`, `min.insync.replicas=2`, and `unclean.leader.election.enable=false` (alongside `offsets.topic.replication.factor=3` and `transaction.state.log.min.isr=2`).
`replication.factor=3` copies every partition across three brokers (ideally across three Availability Zones), `min.insync.replicas=2` guarantees every committed write is persisted by at least two in-sync replicas before acknowledgment, and `unclean.leader.election.enable=false` forbids electing a stale out-of-sync replica if all ISRs drop offline.
On the **producer**, set `acks=all`, `enable.idempotence=true`, `retries=Integer.MAX_VALUE`, `delivery.timeout.ms=120000`, and `max.in.flight.requests.per.connection=5`, ensuring retries never silently reorder or duplicate batches.
On the **consumer**, set `enable.auto.commit=false`, commit offsets strictly after processing/downstream persistence succeeds, and set `isolation.level=read_committed` when consuming from transactional topics.

```properties
# Topic / Broker
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false

# Producer
acks=all
enable.idempotence=true
retries=2147483647
delivery.timeout.ms=120000
max.in.flight.requests.per.connection=5

# Consumer
enable.auto.commit=false
isolation.level=read_committed
```

---

**Q2: What is the difference between at-least-once and exactly-once delivery semantics?**

**At-least-once** delivery guarantees that every acknowledged message will be delivered and processed one or more times—zero data loss, at the risk of duplicate processing during crashes or network timeouts.
Duplicates arise in two ways: (1) without idempotence/transactions, a producer retrying after a lost `ProduceResponse` appends the record twice; (2) if a consumer persists a record to a database and crashes before calling `commitSync()`, the next consumer re-reads and re-processes that offset.
**Exactly-once semantics (EOS)** guarantees that every message is delivered and reflected in downstream state **exactly one time**—zero loss and zero duplicate side effects, even across multi-partition writes and client restarts.
Kafka achieves native EOS end-to-end for Kafka-to-Kafka stream pipelines using idempotent producers (`PID` + sequence numbers), transactional producers (`transactional.id` + epoch fencing + two-phase commit), `sendOffsetsToTransaction()`, and `isolation.level=read_committed` consumers.
When writing outside Kafka (such as to PostgreSQL or Redis), true Kafka transactions do not span the external system, so you achieve effectively-once semantics via at-least-once delivery combined with application-level idempotent writes.

```java
// At-Least-Once consumer: process first, commit after (crash between DB commit and commitSync causes replay)
saveToExternalDb(record);
consumer.commitSync();

// Exactly-Once Kafka-to-Kafka: output write + input offset commit share one atomic transaction
producer.beginTransaction();
producer.send(new ProducerRecord<>("output-topic", record.key(), transform(record.value())));
producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
producer.commitTransaction();
```

---

**Q3: How does the Kafka transactional API achieve exactly-once semantics?**

The Kafka Transactions API unifies multi-partition writes and consumer group offset commits inside a single atomic all-or-nothing unit managed by a broker-side **Transaction Coordinator**.
During startup, `producer.initTransactions()` contacts the coordinator for its `transactional.id`, receives a persistent `PID` and an incremented `producer epoch`, and aborts any incomplete transactions left behind by crashed predecessors.
Inside the processing loop, `producer.beginTransaction()` opens a transaction, and each `producer.send()` registers newly touched target partitions with the coordinator (`AddPartitionsToTxnRequest`) before appending batches marked as transactional.
Next, `producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata())` registers the `__consumer_offsets` partition with the coordinator and writes the pending consumer offsets via `TxnOffsetCommitRequest` (still marked uncommitted).
Finally, `producer.commitTransaction()` executes a **Two-Phase Commit**: Phase 1 writes a durable `PrepareCommit` record to `__transaction_state`, and Phase 2 instructs the coordinator to emit `COMMIT` control markers into every involved output topic partition and `__consumer_offsets`.
Consumers configured with `isolation.level=read_committed` hold back transactional records until the `COMMIT` marker advances the Last Stable Offset (`LSO`), discarding everything marked `ABORT`.

```java
producer.initTransactions();
while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(250));
    if (records.isEmpty()) { continue; }
    producer.beginTransaction();
    Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
    for (ConsumerRecord<String, String> r : records) {
        producer.send(new ProducerRecord<>("enriched-orders", r.key(), r.value()));
        offsets.put(new TopicPartition(r.topic(), r.partition()), new OffsetAndMetadata(r.offset() + 1));
    }
    producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
    producer.commitTransaction();
}
```

---

**Q4: What is a `transactional.id` and what is a producer epoch?**

`transactional.id` is a stable, application-supplied string identifying a logical transactional producer instance across restarts (for example, `"order-enricher-instance-0"` or `"worker-partition-3"`).
Unlike an ephemeral idempotent producer whose 64-bit `PID` changes every time the JVM restarts, mapping a constant `transactional.id` lets the Transaction Coordinator recover state and enforce **zombie fencing**.
The **Producer Epoch** is a 16-bit integer paired with the `PID` inside `__transaction_state`.
Whenever a new (or restarted) producer calls `initTransactions()` with an existing `transactional.id`, the coordinator preserves the `PID`, increments `epoch = epoch + 1`, aborts any uncommitted transaction from the old epoch, and persists the incremented epoch.
Every `ProduceRequest`, `AddPartitionsToTxn`, and `EndTxn` call carries `(PID, epoch)`.
If a previously stalled "zombie" producer wakes up after a long GC pause or network split and attempts to write or commit using `oldEpoch < currentEpoch`, partition leaders and the coordinator immediately reject the request with **`ProducerFencedException`**, guaranteeing two producers with the same `transactional.id` can never interleave writes.

```java
Properties producerProps = new Properties();
producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
// Must remain stable across pod restarts; must NOT collide across concurrently active workers!
producerProps.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "billing-enricher-shard-0");
producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
// Automatically enforces enable.idempotence=true and acks=all
```

---

**Q5: What is `isolation.level=read_committed` and why is it needed for EOS consumers?**

By default, `KafkaConsumer` runs with `isolation.level=read_uncommitted`, meaning it reads every message up to the partition's High Watermark (`HWM`) immediately—including records from open in-flight transactions and records belonging to transactions that later execute `abortTransaction()`.
If a consumer in a `read-process-write` pipeline ran with `read_uncommitted`, it would ingest uncommitted or aborted upstream batches and propagate phantom side effects downstream, completely breaking exactly-once guarantees!
Setting `isolation.level=read_committed` configures the consumer and broker fetch path to enforce strict transactional visibility:
- The broker restricts `read_committed` fetches at the **Last Stable Offset (`LSO`)**, defined as `min(HWM, firstOffsetOfEarliestOpenTransaction)`.
- Inside `FetchResponse`, the broker includes an `abortedTransactions` metadata list; the consumer client buffers records belonging to active transactions until their `COMMIT` marker arrives and silently discards all records belonging to `ABORT` transactions.

Note that if an upstream producer opens a transaction and hangs until `transaction.timeout.ms` (default 60s), `LSO` stalls at that transaction's first offset, pausing `read_committed` consumers on that partition until the transaction commits or times out.

```java
Properties consumerProps = new Properties();
consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, "downstream-ledger-consumer");
consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
consumerProps.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
```

---

**Q6: What is the difference between High Watermark (HWM) and Log End Offset (LEO)?**

**Log End Offset (`LEO`)** is the offset of the **next** record to be written on an individual partition replica—every leader and follower replica has its own independent `LEO`.
When a producer appends 5 records at offsets `10..14` to the leader, the leader's `LEO` immediately advances from `10` to `15`, while lagging followers may still sit at `LEO = 10`.
**High Watermark (`HWM`)** is the highest offset replicated across **all current members of the In-Sync Replicas (`ISR`) set**, specifically `HWM = min(LEO of all replicas in ISR)`.
Kafka guarantees that only records strictly below `HWM` (`offset < HWM`) are considered **committed** and exposed to consumers (up to `HWM` for `read_uncommitted`, and up to `LSO <= HWM` for `read_committed`).
Followers learn the leader's updated `HWM` piggybacked on the subsequent `FetchResponse` in their continuous follower fetch loop.
Because a follower crash removes that slow follower from the ISR (after `replica.lag.time.max.ms`), `HWM` can continue advancing across surviving ISR members instead of blocking indefinitely.

```text
Replica B1 (Leader, ISR):   offsets [0..14] -> LEO = 15, HWM = 12
Replica B2 (Follower, ISR): offsets [0..13] -> LEO = 14
Replica B3 (Follower, ISR): offsets [0..11] -> LEO = 12

Committed & consumer-visible offsets: 0..11 (offset < HWM=12)
Uncommitted in-flight tail:           12..14 (waiting for B3 to fetch before HWM advances)
```

---

**Q7: What is `sendOffsetsToTransaction` and why is it used instead of regular `commitSync`?**

In a consume-transform-produce pipeline, calling `producer.commitTransaction()` followed by a separate `consumer.commitSync()` creates a fatal **dual-write window**.
If the process crashes after `commitTransaction()` succeeds but before `commitSync()` reaches `__consumer_offsets`, the next consumer re-reads the input records and produces duplicate outputs!
Conversely, calling `consumer.commitSync()` before `commitTransaction()` risks permanent data loss if the JVM crashes before `commitTransaction()` finishes.
`producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata())` eliminates this race by enlisting the consumer group's offset update into the **exact same atomic transaction** as the output records.
Under the hood, the producer sends `AddOffsetsToTxnRequest` to the Transaction Coordinator, writes uncommitted offsets via `TxnOffsetCommitRequest` to the Group Coordinator, and lets `commitTransaction()` emit `COMMIT` markers across both output topic partitions and `__consumer_offsets`.
Passing `consumer.groupMetadata()` (replacing the deprecated `String groupId` overload) includes `member.id` and `generation_id`, preventing a stale rebalanced consumer from overwriting offsets owned by another group member.

```java
// Atomic consume-transform-produce: output topic write + __consumer_offsets update commit together
producer.beginTransaction();
for (ConsumerRecord<String, String> r : records) {
    producer.send(new ProducerRecord<>("output-topic", r.key(), transform(r.value())));
    offsets.put(new TopicPartition(r.topic(), r.partition()), new OffsetAndMetadata(r.offset() + 1));
}
producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
producer.commitTransaction(); // Either BOTH output records and offsets commit, or NEITHER
```

---

**Q8: What is unclean leader election and why should it be disabled in production?**

Unclean leader election, controlled by `unclean.leader.election.enable`, determines how the Kafka Controller responds when a partition's leader dies and **zero replicas remain in the ISR** (for example, when an out-of-sync follower is the only surviving replica).
When `unclean.leader.election.enable=false` (the default since Kafka 0.11), the controller refuses to promote an out-of-sync follower.
The partition stays unavailable (`LeaderNotAvailableException`) until at least one ISR member recovers, guaranteeing **zero committed data loss**.
When `unclean.leader.election.enable=true`, the controller prioritizes availability by electing the lagging out-of-sync replica as the new leader immediately.
This causes two catastrophic integrity failures:
1. **Permanent Data Loss:** Every committed record present on the dead ISR replicas after the lagging follower's `LEO` is lost permanently.
2. **Log Divergence & Consumer Offset Corruption:** When the old leader recovers, it truncates its log back to the new leader's lower `LEO`; meanwhile, consumers whose committed offset already exceeded that point silently miss newly written messages at those reused offsets!

Keep `unclean.leader.election.enable=false` in production everywhere except expendable metrics/telemetry streams where uptime overrides data integrity.

```properties
# Broker server.properties or topic-level override:
unclean.leader.election.enable=false
```

---

**Q9: How do you implement application-level idempotency as an alternative to EOS?**

Because Kafka transactions cannot span external databases or HTTP APIs, external sinks achieve effectively-once correctness via **At-Least-Once Kafka consumption + Idempotent Sinks**.
The gold-standard pattern for relational databases (PostgreSQL, MySQL) persists a deduplication key inside the **exact same local ACID transaction** as the domain state update.
Specifically, create a deduplication table keyed by `(topic, partition_id, offset_id)` (or a producer-generated `event_id` UUID).
Inside one SQL transaction (`conn.setAutoCommit(false)`), execute `INSERT INTO processed_kafka_events ... ON CONFLICT DO NOTHING`; if `executeUpdate()` returns `0`, roll back and skip the duplicate immediately.
Otherwise, execute your domain `INSERT ... ON CONFLICT DO UPDATE` (preferring version/timestamp guards so out-of-order replays never regress newer state), call `conn.commit()`, and then call `consumer.commitSync()`.
For Redis or non-SQL APIs, use atomic compare-and-set keys (`SET idemp:<id> IN_PROGRESS NX EX <ttl>`) or vendor-supported `Idempotency-Key` headers, ensuring TTLs exceed your maximum consumer replay horizon.

```java
conn.setAutoCommit(false);
try (PreparedStatement dedup = conn.prepareStatement(
        "INSERT INTO processed_kafka_events (topic, partition_id, offset_id) VALUES (?, ?, ?) ON CONFLICT DO NOTHING");
     PreparedStatement upsert = conn.prepareStatement(
        "INSERT INTO orders (order_id, status) VALUES (?, ?) ON CONFLICT (order_id) DO UPDATE SET status = EXCLUDED.status")) {
    dedup.setString(1, record.topic());
    dedup.setInt(2, record.partition());
    dedup.setLong(3, record.offset());
    if (dedup.executeUpdate() == 0) {
        conn.rollback(); // Already processed cleanly before a previous crash
        return;
    }
    upsert.setString(1, record.key());
    upsert.setString(2, "SETTLED");
    upsert.executeUpdate();
    conn.commit();
}
consumer.commitSync();
```

---

**Q10: What scenarios lead to message loss in Kafka and how do you prevent each?**

Message loss can occur across producer, broker, and consumer layers unless every layer is hardened:
1. **Producer `acks=0` (Fire-and-Forget):** Network drops or broker restarts silently discard buffered messages. *Prevention:* Enforce `acks=all`, `enable.idempotence=true`, `retries=Integer.MAX_VALUE`, and `delivery.timeout.ms=120000`.
2. **Producer `acks=1` + Leader Crash:** Leader acknowledges after writing to its OS page cache and immediately loses power before followers fetch. *Prevention:* Use `acks=all` paired with `replication.factor=3` and `min.insync.replicas=2`.
3. **Ignored Async Producer Exceptions:** Calling `producer.send(rec)` without inspecting `Callback` drops `RecordTooLargeException` or `TimeoutException` silently. *Prevention:* Always register a `Callback` logging/alerting failures and verify `flush()` on shutdown.
4. **Unclean Leader Election (`true`):** Electing a lagging follower truncates committed tail offsets. *Prevention:* Keep `unclean.leader.election.enable=false`.
5. **Consumer Auto-Commit + Async Workers:** `poll()` auto-commits offsets while records sit unprocessed in an in-memory `ExecutorService` queue; a crash skips them. *Prevention:* Set `enable.auto.commit=false` and commit only after downstream persistence finishes.
6. **Retention Expiry During Lag / `auto.offset.reset=latest`:** Broker deletes unconsumed segments (`retention.ms`) or group offsets expire (`offsets.retention.minutes`). *Prevention:* Monitor lag actively and align retention windows with recovery SLAs.

```java
producer.send(record, (metadata, exception) -> {
    if (exception != null) {
        alertAndPersistFailedRecord(record, exception); // Never silently drop async send failures
    }
});
```

---

**Q11: What is a poison pill record and how do you handle it?**

A **poison pill** is any message that consistently throws an unhandled exception when consumed—either because its raw bytes violate the configured deserializer (`RecordDeserializationException`) or because its payload breaks downstream business/schema validation.
Left unhandled, the consumer crashes before committing, restarts (or triggers a rebalance), re-fetches the identical offset, and enters an infinite crash loop that blocks every valid record behind it in that partition.
Crucially, `KafkaConsumer` deserializes records **inside `poll()`**, so a `try/catch` inside your `for (ConsumerRecord r : records)` loop will **never** catch `RecordDeserializationException`!
Handle poison pills cleanly using two layers of defense:
1. Wrap `consumer.poll()` in a `try/catch (RecordDeserializationException ex)` block, extract `ex.topicPartition()` and `ex.offset()`, publish diagnostic metadata to a Dead Letter Queue (`<topic>-dlq`), call `consumer.seek(tp, badOffset + 1)` + `commitSync()`, and keep running—or use `ByteArrayDeserializer` (or Spring Kafka's `ErrorHandlingDeserializer`) so bad bytes never crash `poll()`.
2. Inside the processing loop, route permanent validation failures straight to `<topic>-dlq` (waiting for `dlqProducer.send(dlqRecord).get()` before committing source offsets) and bound transient retries inside `max.poll.interval.ms`.

```java
try {
    records = consumer.poll(Duration.ofMillis(500));
} catch (RecordDeserializationException ex) {
    TopicPartition tp = ex.topicPartition();
    publishDeserFailureToDlq(tp, ex.offset(), ex);
    consumer.seek(tp, ex.offset() + 1);
    consumer.commitSync(Map.of(tp, new OffsetAndMetadata(ex.offset() + 1)));
    continue;
}
```

---

**Q12: What is the transaction coordinator and the `__transaction_state` topic?**

The **Transaction Coordinator** is a dedicated role hosted on one of the Kafka brokers that orchestrates the lifecycle and durability of distributed transactions for a subset of `transactional.id` values.
To scale horizontally without a single bottleneck, Kafka partitions transaction management across the internal compacted topic `__transaction_state` (default 50 partitions, configured via `transaction.state.log.num.partitions`).
When a transactional producer executes `FindCoordinator(KeyType=TRANSACTION, key=transactional.id)`, any broker computes `Math.abs(transactionalId.hashCode()) % numPartitions` and returns the **leader broker** of that `__transaction_state` partition as the producer's Transaction Coordinator.
Every durable state transition—allocating `(PID, epoch)`, registering touched topic partitions (`Ongoing`), writing Phase-1 intent (`PrepareCommit` / `PrepareAbort`), and recording completion (`CompleteCommit` / `CompleteAbort`)—is appended to `__transaction_state` before proceeding.
If the coordinator broker crashes, the Kafka Controller elects an in-sync follower of that `__transaction_state` partition as the new coordinator, which replays its log segment to resume active transactions and transmit pending `WriteTxnMarkers` without losing atomicity.
In production, always enforce `transaction.state.log.replication.factor=3` and `transaction.state.log.min.isr=2`.

```properties
# Broker settings protecting __transaction_state durability:
transaction.state.log.num.partitions=50
transaction.state.log.replication.factor=3
transaction.state.log.min.isr=2
transaction.max.timeout.ms=900000
```

---

**Q13: How does `min.insync.replicas` interact with `acks=all` and `replication.factor`?**

`min.insync.replicas` is a broker/topic safety floor that **only** takes effect when a producer writes with `acks=all` (or `-1`); producers running with `acks=0` or `acks=1` ignore `min.insync.replicas` completely!
When `acks=all` is configured, the partition leader checks the size of its current In-Sync Replicas (`ISR`) set upon receiving a `ProduceRequest`:
- If `ISR_size < min.insync.replicas`, the leader rejects the batch immediately with `NotEnoughReplicasException` without appending it—protecting durability over write availability.
- If `ISR_size >= min.insync.replicas`, the leader appends the batch locally and waits until **all currently active members of the ISR** (which is at least `min.insync.replicas`, and could be all `replication.factor` brokers if healthy!) have fetched and written the batch before returning `ProduceResponse`.

Notice the common misconception: `acks=all` does **not** stop waiting after just `min.insync.replicas` replicas acknowledge when all 3 replicas are healthy; it waits for **every replica currently in the ISR**, while `min.insync.replicas` guarantees the ISR cannot shrink below a safe quorum.
With `replication.factor=3` and `min.insync.replicas=2`, the cluster tolerates `3 - 2 = 1` broker failure seamlessly while still rejecting single-replica writes if 2 brokers go down.

```properties
# Healthy cluster (3/3 in ISR): acks=all waits for all 3 replicas
# 1 broker down (2/3 in ISR >= minISR=2): acks=all succeeds on remaining 2 replicas
# 2 brokers down (1/3 in ISR < minISR=2): broker throws NotEnoughReplicasException
replication.factor=3
min.insync.replicas=2
```

---

**Q14: What is the two-phase commit in Kafka transactions?**

Kafka implements a coordinator-driven **Two-Phase Commit (2PC)** inside `producer.commitTransaction()` (and `abortTransaction()`) so writes spanning multiple output partitions and `__consumer_offsets` become visible or discarded atomically:
- **Preparation (Ongoing phase):** During `send()` and `sendOffsetsToTransaction()`, the producer registers every participating `TopicPartition` and `__consumer_offsets` partition with the Transaction Coordinator (`AddPartitionsToTxn` / `AddOffsetsToTxn`) and appends uncommitted data batches (`isTransactional=true`) to partition leaders.
- **Phase 1 — Decision Logging (`PrepareCommit` / `PrepareAbort`):** When the producer calls `commitTransaction()`, it sends `EndTxnRequest(COMMIT)`. The Transaction Coordinator appends a `PrepareCommit` record into `__transaction_state` and waits for its ISR replication (`transaction.state.log.min.isr`). Once persisted, the transaction is irreversibly committed—even if the coordinator crashes milliseconds later, the newly elected coordinator completes Phase 2! The coordinator immediately responds `OK` to the producer so the client does not block on marker fan-out.
- **Phase 2 — Marker Fan-Out (`WriteTxnMarkers` + `CompleteCommit`):** Asynchronously, the coordinator dispatches `WriteTxnMarkersRequest(COMMIT)` to every participating partition leader (output topics + `__consumer_offsets`), appending `COMMIT` control batches that advance each partition's `LSO`, then logs `CompleteCommit` in `__transaction_state`.

```java
try {
    producer.beginTransaction();
    producer.send(new ProducerRecord<>("ledger-out", key, value));
    producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
    producer.commitTransaction(); // Triggers Phase 1 (PrepareCommit) -> Phase 2 (WriteTxnMarkers)
} catch (KafkaException e) {
    producer.abortTransaction();  // Logs PrepareAbort -> writes ABORT control markers
}
```

---

**Q15: How do you monitor consumer lag and what does high lag indicate?**

Consumer lag for partition `P` is defined as `Log End Offset (LEO) - Committed Offset` (and for `read_committed` consumers, effective lag is `LSO - Committed Offset`).
In operations, inspect lag ad-hoc via `kafka-consumer-groups.sh --describe --group <group>`, or programmatically using `AdminClient.listConsumerGroupOffsets()` paired with `AdminClient.listOffsets(OffsetSpec.latest())`.
For continuous production alerting, expose client JMX metrics (`records-lag-max`, `records-consumed-rate`), scrape broker offsets via **Prometheus `kafka_exporter`** (`kafka_consumergroup_lag`), or deploy **LinkedIn Burrow**, which evaluates lag **velocity** (`OK`, `WARN`, `ERR`, `STALL`) over sliding windows rather than static thresholds.
Rising or sustained high lag indicates one or more bottlenecks:
1. Downstream processing slowness (database lock contention, slow external HTTP APIs, unoptimized per-record work).
2. Under-provisioned consumer concurrency (fewer consumers than partitions, or skewed hot keys overloading a single partition).
3. Continuous rebalance storms (`max.poll.interval.ms` exceeded or unstable pods stuck in `PreparingRebalance`).
4. Upstream traffic spikes outstripping consumer drain capacity.

Always pair lag count with **lag trend**, **estimated time-lag (`lag / consume_rate`)**, and **group state (`Stable`)**—because `lag == 0` can also mask a dead upstream producer or a buggy consumer swallowing exceptions!

```bash
# Inspect per-partition CURRENT-OFFSET, LOG-END-OFFSET, and LAG:
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group payment-enricher-eos-group

# Inspect group coordinator state (Stable vs PreparingRebalance) and active members:
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group payment-enricher-eos-group --state
```
