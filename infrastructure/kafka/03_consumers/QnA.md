# Kafka Consumers: Questions and Answers

**Q1: What is a consumer group and how does Kafka guarantee each partition is consumed by only one consumer?**

A consumer group is a logical cluster of consumer instances identified by a shared `group.id` property.
Kafka uses consumer groups to horizontally scale topic consumption while preserving strict per-partition ordering.
When consumers subscribe to a topic with `P` partitions, a designated broker called the **Group Coordinator** orchestrates membership.
The coordinator is chosen by hashing the group name (`Math.abs(groupId.hashCode()) % offsetsTopicPartitions`) and selecting the leader of that `__consumer_offsets` partition.
All group members transmit `JoinGroupRequest` payloads to the coordinator, which elects the first arriving member as the **Group Leader**.
The Group Leader receives the full list of active member subscriptions, runs the configured `PartitionAssignor` locally, and maps each `TopicPartition` to at most one `member.id`.
The leader returns this assignment plan inside `SyncGroupRequest`, and the coordinator distributes each member's disjoint partition list via `SyncGroupResponse`.
Every rebalance monotonically increments a `generation_id`, so stale zombie consumers attempting offset commits with an old generation are rejected with `ILLEGAL_GENERATION`.
If the number of active consumers exceeds `P`, excess consumers sit idle as hot standbys until an active peer fails.

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "orders-billing-workers");
props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        CooperativeStickyAssignor.class.getName());
```

---

**Q2: What is the difference between `session.timeout.ms`, `heartbeat.interval.ms`, and `max.poll.interval.ms`?**

These three timeouts separate **process/network liveness** from **application processing progress**.
`heartbeat.interval.ms` (default `3000` ms) controls how frequently the consumer's background heartbeat thread sends `HeartbeatRequest` RPCs to the Group Coordinator.
`session.timeout.ms` (default `45000` ms in Kafka 3.x) defines how long the coordinator waits without a heartbeat before declaring a member dead (`SIGKILL`, hardware failure, or network partition) and starting a rebalance.
Always configure `heartbeat.interval.ms <= session.timeout.ms / 3` so at least three heartbeat attempts fit inside one session window, tolerating transient GC pauses or packet drops.
By contrast, `max.poll.interval.ms` (default `300000` ms = 5 minutes) protects the group against **application livelocks** where the JVM and heartbeat thread stay healthy, yet the main thread hangs inside slow processing code.
Every `consumer.poll()` resets `lastPollMs`; if `now - lastPollMs > max.poll.interval.ms`, the background thread stops heartbeating and sends an explicit `LeaveGroupRequest`.
The coordinator immediately reassigns that member's partitions to healthy peers.
Additionally, `max.poll.interval.ms` acts as `rebalance.timeout.ms`, bounding how long active members have to finish their current batch and rejoin during a rebalance.

```java
props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, "30000");     // Coordinator crash timeout: 30s
props.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG, "3000");   // 1/10 of session timeout (< 1/3)
props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, "180000");  // Max processing gap: 3 minutes
props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "100");         // Bound batch size to stay well under 180s
```

---

**Q3: What are the risks of auto-commit (`enable.auto.commit=true`) and when should you use manual commit?**

When `enable.auto.commit=true` (the default), `KafkaConsumer` does not commit each record immediately as your code iterates over it.
Instead, inside every `poll()` call (and inside `close()`), the client checks whether `auto.commit.interval.ms` (default `5000` ms) has elapsed since the previous commit.
If the interval has passed, it asynchronously commits the **highest offsets returned by the prior `poll()` call** across all assigned partitions.
This behavior introduces two opposite reliability risks depending on your processing architecture:
- **Duplicate processing:** If the consumer finishes processing 400 records and crashes at 4.2 seconds before the next `poll()` commits, those 400 records are replayed upon restart.
- **Silent data loss:** If your application hands polled records off to an asynchronous thread pool and calls `poll()` again before background threads finish persisting them, Kafka advances the committed offset past records still sitting unprocessed in memory; a crash drops them permanently.

Disable auto-commit (`enable.auto.commit=false`) whenever you write to external databases, trigger non-idempotent side effects, require strict at-least-once semantics, or decouple polling from worker threads.
Use auto-commit only for ephemeral telemetry or loss-tolerant monitoring pipelines with strictly synchronous processing inside the poll loop.

```java
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(250));
for (ConsumerRecord<String, String> record : records) {
    saveOrderToDatabase(record);
}
consumer.commitSync(); // Committed strictly after downstream persistence succeeds
```

---

**Q4: What is the difference between `commitSync()` and `commitAsync()`?**

`commitSync()` is a blocking operation that sends an `OffsetCommitRequest` to the Group Coordinator and halts the caller thread until the broker responds.
If the commit encounters retriable errors (`RetriableCommitFailedException`), `commitSync()` automatically retries until it succeeds, times out, or hits a fatal error (`CommitFailedException` or `WakeupException`).
This gives strong consistency guarantees at the expense of adding one network round-trip stall to every commit boundary.
`commitAsync()` is non-blocking: it queues the `OffsetCommitRequest` on the network client and returns immediately, invoking an optional `OffsetCommitCallback` once the broker replies.
Crucially, `commitAsync()` performs **no automatic retries** to avoid the **Out-of-Order Commit Hazard**.
If commit for offset `100` failed transiently, commit for offset `200` succeeded in the meantime, and `100` retried afterward, `__consumer_offsets` would overwrite backward from `200` to `100`, causing duplicate processing on crash.
In production, pair both methods: run `commitAsync()` inside the main loop for maximum throughput, and call `commitSync()` inside `onPartitionsRevoked()` and the `finally` shutdown block.

```java
try {
    while (running) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(200));
        for (ConsumerRecord<String, String> r : records) {
            processOrder(r);
        }
        consumer.commitAsync((offsets, ex) -> {
            if (ex != null) {
                log.warn("Async commit failed for {}: {}", offsets, ex.getMessage());
            }
        });
    }
} finally {
    consumer.commitSync(); // Blocking final commit guarantees last processed offsets are durable
    consumer.close();
}
```

---

**Q5: What does `ConsumerRebalanceListener` do and why is it critical for correctness?**

`ConsumerRebalanceListener` provides synchronous lifecycle hooks executed directly on the `poll()` thread whenever partition ownership changes during a rebalance.
Because these callbacks run on the consumer's owning thread, calling `consumer.commitSync()`, `consumer.seek()`, or mutating consumer-local maps inside them is completely thread-safe.
The interface exposes three callbacks:
- `onPartitionsRevoked(Collection<TopicPartition>)`: Called right before partitions are yielded back to the coordinator (all partitions under eager protocols; only migrating partitions under cooperative protocols).
- `onPartitionsAssigned(Collection<TopicPartition>)`: Called after `SyncGroup` completes and before `poll()` delivers any messages from the newly assigned partitions.
- `onPartitionsLost(Collection<TopicPartition>)`: Called only when partitions were already evicted unexpectedly (e.g., `max.poll.interval.ms` exceeded).

Without `onPartitionsRevoked()`, buffered writes or uncommitted processed offsets are lost when partitions migrate, triggering unnecessary duplicate processing or split-brain cache flushes.
Without `onPartitionsAssigned()`, applications persisting offsets in an external relational database cannot call `consumer.seek()` to align Kafka with their DB checkpoints.
Never call `commitSync()` inside `onPartitionsLost()` because the member's generation is already fenced; only clean up local state there.

```java
consumer.subscribe(List.of("orders"), new ConsumerRebalanceListener() {
    @Override
    public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
        flushDomainBuffers(partitions);
        consumer.commitSync(extractPendingOffsets(partitions));
    }

    @Override
    public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
        for (TopicPartition tp : partitions) {
            externalOffsetRepo.findOffset(tp).ifPresent(offset -> consumer.seek(tp, offset));
        }
    }

    @Override
    public void onPartitionsLost(Collection<TopicPartition> partitions) {
        dropLocalBuffers(partitions); // Never commit here; generation is already invalid
    }
});
```

---

**Q6: What is the difference between `CooperativeStickyAssignor` and eager rebalance protocols?**

Eager rebalance protocols—used by `RangeAssignor`, `RoundRobinAssignor`, and `StickyAssignor`—enforce a **stop-the-world** pause across the entire consumer group whenever membership or partition metadata changes.
Before sending `JoinGroupRequest`, every consumer must invoke `onPartitionsRevoked()` for **all** of its currently assigned partitions, halting consumption group-wide until `SyncGroup` finishes.
For stateful consumers managing large in-memory caches or RocksDB stores, this stop-the-world pause causes latency spikes and cascading consumer lag.
By contrast, `CooperativeStickyAssignor` implements **Incremental Cooperative Rebalancing (KIP-429)**.
In Turn 1, consumers retain ownership of their partitions while declaring current assignments inside `JoinGroup` subscription metadata.
The Group Leader computes the balanced target state and revokes **only** the subset of partitions that actually need to move to another consumer; retained partitions never stop polling.
In Turn 2, the newly freed partitions are immediately assigned to their destination consumers via a second quick rebalance.
When migrating an existing production group from `RangeAssignor`, perform a two-step rolling restart to avoid `InconsistentGroupProtocolException` caused by mixing `EAGER` and `COOPERATIVE` members.

```java
// Step 1 rolling deployment (maintains EAGER compatibility with existing RangeAssignor pods):
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        List.of(RangeAssignor.class.getName(), CooperativeStickyAssignor.class.getName()));

// Step 2 rolling deployment (all pods now support COOPERATIVE; switch exclusively):
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        CooperativeStickyAssignor.class.getName());
```

---

**Q7: How do you implement a Dead Letter Queue pattern in Kafka consumers?**

A Dead Letter Queue (DLQ) isolates unprocessable "poison pill" records so one bad payload never stalls an entire partition or triggers repeated rebalance storms.
First, configure `ByteArrayDeserializer` (or handle `RecordDeserializationException`) so malformed bytes do not crash inside `poll()` before your error-handling code can inspect them.
Second, separate **permanent failures** (invalid JSON, schema violation, missing mandatory fields) from **transient failures** (DB connection timeout, HTTP `503`).
Permanent failures go straight to `<source-topic>-dlq`, while transient failures undergo bounded retries with backoff—either briefly in-memory inside `max.poll.interval.ms` or asynchronously via non-blocking retry topics (`<topic>-retry-1`, `<topic>-retry-2`).
Third, preserve the original raw key and value bytes, copy existing headers, and attach diagnostic headers (`x-dlq-original-topic`, `x-dlq-original-partition`, `x-dlq-original-offset`, `x-dlq-exception-class`, `x-dlq-exception-message`).
Fourth, block synchronously on `dlqProducer.send(dlqRecord).get()` **before** committing the source partition's offset so the failed record is durably preserved before advancing.
In Spring Kafka, `DefaultErrorHandler` paired with `DeadLetterPublishingRecoverer` automates this entire workflow.

```java
try {
    processPayload(record);
} catch (PermanentValidationException ex) {
    ProducerRecord<byte[], byte[]> dlq =
            new ProducerRecord<>(record.topic() + "-dlq", record.key(), record.value());
    record.headers().forEach(dlq.headers()::add);
    dlq.headers().add("x-dlq-original-offset", Long.toString(record.offset()).getBytes(StandardCharsets.UTF_8));
    dlq.headers().add("x-dlq-exception-message", ex.getMessage().getBytes(StandardCharsets.UTF_8));
    dlqProducer.send(dlq).get(); // Confirm DLQ write succeeded before committing source offset
}
consumer.commitSync(Map.of(
        new TopicPartition(record.topic(), record.partition()),
        new OffsetAndMetadata(record.offset() + 1)
));
```

---

**Q8: How does `consumer.seek()` work and what are the use cases?**

`consumer.seek(TopicPartition partition, long offset)` mutates the consumer's in-memory fetch position for a given partition without sending any RPC to `__consumer_offsets`.
The new cursor takes effect on the very next `poll()` invocation, which issues `FetchRequest`s starting from `offset`.
Because `seek()` acts only on partitions already owned by that consumer instance, you must invoke it either after `consumer.assign(partitions)` or after group assignment finishes (typically inside `ConsumerRebalanceListener.onPartitionsAssigned()`).
Companion methods include `seekToBeginning(partitions)` to jump to the Log Start Offset and `seekToEnd(partitions)` to jump to the Log End Offset.
Primary production use cases include:
- **External DB Offset Synchronization:** Loading an ACID database checkpoint inside `onPartitionsAssigned()` and seeking to keep Kafka and RDBMS state strictly consistent.
- **Poison Pill Bypass:** Catching `RecordDeserializationException` and calling `consumer.seek(ex.topicPartition(), ex.offset() + 1)` to skip an unparseable frame after logging/archiving it.
- **Transactional Rollback Recovery:** Rewinding consumer positions back to the last committed offset after calling `producer.abortTransaction()` so failed batches are cleanly re-consumed.
- **Historical Replay:** Seeking back to an earlier offset or timestamp-resolved offset after shipping a bug fix.

```java
@Override
public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
    for (TopicPartition tp : partitions) {
        long dbSavedNextOffset = offsetDao.loadNextOffset(groupId, tp.topic(), tp.partition());
        if (dbSavedNextOffset >= 0) {
            consumer.seek(tp, dbSavedNextOffset);
        }
    }
}
```

---

**Q9: What is `auto.offset.reset` and when does it take effect?**

`auto.offset.reset` is a fallback cursor initialization policy that activates **only** when the consumer cannot locate a valid starting offset for an assigned partition.
During normal service restarts where valid committed offsets remain stored in `__consumer_offsets`, `auto.offset.reset` is ignored completely.
It takes effect strictly in three situations:
1. A newly created `group.id` subscribes to a topic for the first time with no prior commits.
2. Existing committed offsets expired because all consumers stayed offline past `offsets.retention.minutes` (default 7 days).
3. The committed offset points to an old log segment already purged by broker retention (`retention.ms` or `retention.bytes`), triggering `OffsetOutOfRangeException`.

Three values are supported:
- `earliest`: Resets the consumer cursor to the partition's Log Start Offset (replaying all available history).
- `latest` (default): Resets the cursor to the Log End Offset (reading only newly arrived events going forward).
- `none`: Immediately throws `NoOffsetForPartitionException` so the consumer halts instead of silently skipping or replaying data.

Use `earliest` for event-sourced projections on initial launch, and consider `none` in strict financial pipelines where unexpected offset loss must alert operators immediately.

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "billing-ledger-service");
props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "none"); // Fail loudly if offsets unexpectedly vanish
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
```

---

**Q10: How do you safely process records in multiple threads while maintaining correct offset commits?**

`KafkaConsumer` is explicitly single-threaded: calling `poll()`, `commitSync()`, or `seek()` concurrently from multiple threads immediately throws `ConcurrentModificationException` (only `wakeup()` is thread-safe).
To scale processing across multiple threads safely, choose between two proven patterns:
1. **Consumer-Per-Thread:** Instantiate `N` separate `KafkaConsumer` instances (`N <= partition count`), each pinned to its own dedicated thread under the same `group.id`. Each thread polls, processes, and commits independently with zero cross-thread synchronization and strict per-partition ordering.
2. **Single Consumer Poll Loop + Worker `ExecutorService` with `pause()`/`resume()`:** Use this when slow external I/O (HTTP calls, remote DB RPCs) limits throughput and you want higher concurrency or non-blocking polling.

In Pattern 2, never commit an offset until worker tasks finish, and never allow out-of-order completion to commit a higher offset while an earlier offset in the same partition is still executing or failed.
Instead, group polled records by `TopicPartition`, dispatch each partition's batch as a sequential task to preserve ordering, call `consumer.pause(busyPartitions)`, and continue calling `consumer.poll(Duration.ofMillis(100))` on the main thread so heartbeats and `max.poll.interval.ms` stay healthy.
Once a partition's task completes on the worker pool, the main poll thread calls `consumer.resume()` and `commitSync()` for that partition's contiguous completed offset.

```java
// Main poll thread safely coordinates worker futures, backpressure, and contiguous commits:
consumer.pause(inFlightPartitions);
consumer.poll(Duration.ofMillis(100)); // Sends heartbeats and resets max.poll.interval.ms without pulling new data
for (TopicPartition tp : collectCompletedPartitionTasks()) {
    long lastProcessedOffset = completedFutures.remove(tp).join();
    readyToCommit.put(tp, new OffsetAndMetadata(lastProcessedOffset + 1));
    consumer.resume(List.of(tp));
}
if (!readyToCommit.isEmpty()) {
    consumer.commitSync(readyToCommit);
}
```

---

**Q11: What is the difference between `consumer.subscribe()` and `consumer.assign()`?**

`consumer.subscribe()` enrolls the consumer in Kafka's dynamic **Consumer Group Protocol** using `group.id`.
The Group Coordinator tracks heartbeats, elects a Group Leader, distributes partitions automatically using the configured `PartitionAssignor`, handles rolling scale-out or crash failover via rebalancing, and invokes `ConsumerRebalanceListener` hooks.
Additionally, `subscribe()` supports Java `Pattern` regex matching (for example, `Pattern.compile("orders-.*")`) to auto-discover newly created topics matching a naming convention.
Conversely, `consumer.assign(Collection<TopicPartition>)` performs **manual static partition assignment**, bypassing the Group Coordinator completely.
With `assign()`, there is no `JoinGroup`, no `SyncGroup`, no heartbeat thread eviction, and zero automatic partition failover if a consumer node crashes.
You may still configure `group.id` with `assign()` to store offsets in `__consumer_offsets` via `commitSync()`, or omit `group.id` entirely for stateless inspection or replay jobs.
Both methods are mutually exclusive on the same `KafkaConsumer` instance—calling `assign()` after `subscribe()` (or vice versa) throws `IllegalStateException`.

```java
// Dynamic group coordination with automatic rebalance and failover:
consumer.subscribe(List.of("orders-events"), rebalanceListener);

// Static manual partition assignment (no Group Coordinator, no automatic rebalancing):
List<TopicPartition> staticPartitions = List.of(
        new TopicPartition("orders-events", 0),
        new TopicPartition("orders-events", 1)
);
consumer.assign(staticPartitions);
```

---

**Q12: How do you replay events from a specific timestamp in Kafka?**

Kafka supports timestamp-based offset resolution through `consumer.offsetsForTimes(Map<TopicPartition, Long>)`.
Every log segment on a Kafka broker maintains a `.timeindex` file alongside `.index` and `.log`, mapping message timestamps (`CreateTime` or `LogAppendTime`) to physical offsets.
To replay from a specific point in time, first obtain partition assignment (via `partitionsFor(topic)` + `assign()`, or inside `onPartitionsAssigned()` when using `subscribe()`).
Build a map associating each target `TopicPartition` with the desired epoch millisecond timestamp and call `offsetsForTimes()`.
The broker returns an `OffsetAndTimestamp` pointing to the **first offset in that partition whose timestamp is `>= targetTimestamp`**.
Always guard against **`null` values** in the returned map: if all messages in a partition have timestamps earlier than `targetTimestamp`, `offsetsForTimes()` returns `null` for that partition, so you should call `seekToEnd()` instead of dereferencing `match.offset()`.
For bounded replay (stopping at the point in time when the replay began), snapshot `consumer.endOffsets(partitions)` upfront and stop once `consumer.position(tp) >= endOffsets.get(tp)`.

```java
long targetMs = Instant.now().minus(2, ChronoUnit.HOURS).toEpochMilli();
Map<TopicPartition, Long> query = partitions.stream()
        .collect(Collectors.toMap(tp -> tp, tp -> targetMs));

Map<TopicPartition, OffsetAndTimestamp> matches = consumer.offsetsForTimes(query);
for (TopicPartition tp : partitions) {
    OffsetAndTimestamp match = matches.get(tp);
    if (match != null) {
        consumer.seek(tp, match.offset());
    } else {
        consumer.seekToEnd(List.of(tp)); // No records exist >= targetMs in this partition
    }
}
```

---

**Q13: What happens if `max.poll.interval.ms` is exceeded?**

When the elapsed time since the previous `consumer.poll()` invocation exceeds `max.poll.interval.ms` (default 300,000 ms = 5 minutes), Kafka treats the application thread as livelocked or stalled.
Even though the JVM process and network socket remain healthy, the consumer's background **Heartbeat Thread** detects `now - lastPollMs > max.poll.interval.ms`.
The background thread immediately stops sending `HeartbeatRequest`s and transmits an explicit `LeaveGroupRequest` to the Group Coordinator.
Upon receiving `LeaveGroup`, the coordinator shifts the group into `PreparingRebalance` and reassigns the stalled consumer's partitions to other active group members.
When the slow consumer eventually finishes processing its batch and calls `commitSync()`, the coordinator rejects the request with `CommitFailedException` because its `generation_id` and `member.id` have been revoked.
On the next `poll()`, `ConsumerRebalanceListener.onPartitionsLost()` fires instead of `onPartitionsRevoked()`, and the client rejoins the group with a fresh `member.id`.
Because the uncommitted batch was reassigned to another consumer, those records get reprocessed—creating a continuous rebalance storm if caused by a poison record.
Prevent this by reducing `max.poll.records`, pausing partitions during slow async work, or raising `max.poll.interval.ms`.

```java
// Prevent max.poll.interval.ms eviction when average record processing takes ~1.5 seconds:
props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "25");         // 25 * 1.5s = ~37.5s per batch
props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, "300000"); // 300s >> 37.5s safety margin
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        CooperativeStickyAssignor.class.getName());
```

---

**Q14: What is `fetch.min.bytes` and how does it affect consumer throughput vs latency?**

`fetch.min.bytes` (default `1` byte) defines the minimum total payload volume across all partitions in a `FetchRequest` that the broker waits to accumulate before returning a `FetchResponse`.
It works directly in tandem with `fetch.max.wait.ms` (default `500` ms), which caps how long the broker holds the fetch request open if `fetch.min.bytes` has not yet been satisfied.
With the default of `1` byte, the broker replies immediately as soon as any single record is appended to a requested partition.
This delivers minimal latency (single-digit milliseconds) at the cost of small TCP frames, frequent `poll()` wakeups, and higher broker/client CPU overhead under light or steady streams.
Increasing `fetch.min.bytes` (for instance, to `65536` = 64 KB or `1048576` = 1 MB) instructs the broker to coalesce incoming writes until either the byte threshold is reached or `fetch.max.wait.ms` expires, whichever occurs first.
Higher `fetch.min.bytes` values significantly increase consumer throughput and compression/decompression efficiency for batch analytics or ETL pipelines, while consciously trading up to `fetch.max.wait.ms` of added tail latency when message arrival rate drops.

```java
// High-throughput analytics profile (coalesces large fetch batches; trades up to 500ms tail latency):
props.put(ConsumerConfig.FETCH_MIN_BYTES_CONFIG, String.valueOf(256 * 1024)); // 256 KB minimum fetch
props.put(ConsumerConfig.FETCH_MAX_WAIT_MS_CONFIG, "500");                    // Max 500ms wait if sparse
props.put(ConsumerConfig.MAX_PARTITION_FETCH_BYTES_CONFIG, String.valueOf(4 * 1024 * 1024)); // 4 MB/part
```

---

**Q15: How do you implement exactly-at-most-once processing with Kafka consumers?**

**At-most-once** processing guarantees that a record is processed **at most one time**—never duplicated, at the cost of potential message loss if a failure occurs mid-processing.
This semantic fits real-time dashboard counters, live stock tickers, or non-critical notifications where displaying duplicate alerts is worse than dropping an event during a pod crash.
To implement strict at-most-once on the consumer side:
1. Disable automatic commits (`enable.auto.commit=false`) so commit timing never drifts across `poll()` intervals.
2. Call `consumer.poll()` to retrieve a batch of records.
3. Immediately invoke `consumer.commitSync()` **before** processing any record in the batch, blocking until `__consumer_offsets` durably records `lastOffset + 1`.
4. Only after `commitSync()` returns successfully, execute your business logic on the batch.

If the consumer crashes partway through step 4, the incoming group member starts from `lastOffset + 1` and never re-executes any record from the interrupted batch.
(If instead you require zero loss **and** zero duplicate side effects—true **exactly-once** rather than **at-most-once**—use Kafka Transactions via `sendOffsetsToTransaction` for Kafka-to-Kafka flows, or persist `(topic, partition, offset)` inside the same local ACID database transaction as your state mutation.)

```java
// Strict At-Most-Once consumer pattern: synchronous offset commit BEFORE processing
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(200));
    if (records.isEmpty()) {
        continue;
    }
    consumer.commitSync(); // Persist next offsets first; crash during loop never causes duplicates
    for (ConsumerRecord<String, String> record : records) {
        emitRealtimeMetricNotification(record);
    }
}
```
