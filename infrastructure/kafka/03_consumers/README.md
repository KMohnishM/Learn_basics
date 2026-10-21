# Module 3: Kafka Consumers Deep Dive

Apache Kafka consumers use a pull-based model backed by a distributed group coordination protocol. Unlike traditional message brokers (such as RabbitMQ or JMS) where the server pushes messages and tracks per-message acknowledgments, Kafka shifts consumption state to the client and the `__consumer_offsets` compacted log. This architectural decision enables sequential disk reads, zero-copy network transfers (`sendfile`), consumer-controlled backpressure, and linear horizontal scaling across partitions.

This module covers the internal mechanics of the Kafka Consumer protocol, liveness and heartbeat tuning, offset commit semantics, rebalance safety, partition assignment algorithms, seeking and time-travel replay, multi-threaded execution patterns, Dead Letter Queue (DLQ) architectures, and performance tuning, followed by complete, runnable Java implementations.

## Prerequisites and Project Dependencies

All Java examples in this module target Java 17+ and Apache Kafka client `3.7.x` (compatible with Kafka `3.4+` clusters such as `confluentinc/cp-kafka:7.4.0`). Add the following dependency to your `pom.xml`:

```xml
<dependencies>
    <dependency>
        <groupId>org.apache.kafka</groupId>
        <artifactId>kafka-clients</artifactId>
        <version>3.7.0</version>
    </dependency>
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-simple</artifactId>
        <version>2.0.12</version>
    </dependency>
</dependencies>
```

---

## 1. Consumer Group Protocol and Group Coordinator Internals

### Why Consumer Groups Exist

A Kafka topic is divided into `P` ordered, immutable append-only partitions. To scale reads without breaking per-partition ordering, Kafka introduces the **Consumer Group** abstraction, identified by the `group.id` configuration property.

Kafka enforces one fundamental invariant for every active consumer group:

> **Partition Exclusivity Invariant:** At any given moment within a single consumer group, each partition of a subscribed topic is assigned to **at most one** consumer instance.

This invariant yields two orthogonal messaging patterns simultaneously:

1. **Queue / Competing Consumers (within a group):** Consumers sharing the same `group.id` divide the partitions among themselves. Adding instances scales throughput linearly up to `P`. If there are `N > P` consumers in a group, `N - P` consumers remain idle as hot standbys.
2. **Publish-Subscribe (across groups):** Separate applications (for example, `billing-service` and `fraud-detector`) use distinct `group.id` values. Each group receives every message independently and maintains its own cursor in `__consumer_offsets`.

### Group Coordinator Discovery and Handshake

Every consumer group is managed by a single broker designated as its **Group Coordinator**. Kafka distributes coordination across the cluster rather than relying on a central bottleneck:

1. **Coordinator Hashing:** When a consumer starts, it issues a `FindCoordinator` request to any bootstrap broker. The broker hashes `group.id` to determine which partition of the internal `__consumer_offsets` topic owns that group:

   ```text
   coordinator_partition = Math.abs(group.id.hashCode()) % offsets.topic.num.partitions
   ```

   Whoever is the **leader broker** of `coordinator_partition` becomes the Group Coordinator for that `group.id`.

2. **JoinGroup Phase:** All consumers in the group send a `JoinGroupRequest` containing their `member.id`, `session.timeout.ms`, `rebalance.timeout.ms` (set to `max.poll.interval.ms`), and supported `PartitionAssignor` metadata (subscribed topics + protocol).
3. **Leader Election Inside the Group:** The coordinator waits for existing members to rejoin (or until `rebalance.timeout.ms` expires). It selects the **first** consumer to join as the **Group Leader** and sends it the full list of active members and their subscriptions in the `JoinGroupResponse`. All other consumers receive an empty member list.
4. **Client-Side Assignment Computation:** The Group Leader executes the chosen `PartitionAssignor` algorithm locally in client memory to map every `TopicPartition` to a `member.id`. Computing assignments on the client keeps broker CPU free and allows custom application assignors without upgrading brokers.
5. **SyncGroup Phase:** Every consumer sends a `SyncGroupRequest` to the coordinator. The leader includes the full assignment plan; followers send empty plans. The coordinator validates the assignment, persists group metadata into `__consumer_offsets`, increments the **generation ID**, and distributes each consumer's individual `TopicPartition` list in the `SyncGroupResponse`.

### Generation ID and Static Group Membership

Every rebalance increments an integer `generation_id` on the Group Coordinator. Every subsequent `HeartbeatRequest` and `OffsetCommitRequest` must carry `(member.id, generation_id)`. If a stalled consumer wakes up after missing a rebalance and attempts to commit offsets with an outdated generation ID, the coordinator rejects it with `ILLEGAL_GENERATION` (`CommitFailedException`).

To prevent unnecessary rebalances during brief rolling restarts or Kubernetes pod rescheduling, Kafka supports **Static Group Membership** (KIP-345). Setting a stable `group.instance.id` (for example, `"worker-pod-0"`) tells the coordinator not to trigger a rebalance when the consumer disconnects gracefully without sending `LeaveGroup`, provided it reconnects within `session.timeout.ms` using the same `group.instance.id`.

### Consumer Group State Machine

On the Group Coordinator, every consumer group transitions through five well-defined states:

```text
                       first JoinGroup arrives
     +---------+ ------------------------------------> +--------------------+
     |  Empty  |                                       | PreparingRebalance |
     +---------+ <------------------------------------ +--------------------+
       |     ^        all members left / timed out        |              ^
       |     |                                            | JoinGroup    | new member joins,
       |     |                                            | window ends  | member leaves,
       |     |                                            v              | heartbeat expires,
       |     |        all members left         +---------------------+   | or topic metadata
       |     +-------------------------------- | CompletingRebalance |   | changes
       |     |                                 +---------------------+   |
       |     |                                            |              |
       |     |                                            | SyncGroup    |
       |     |                                            | succeeds     |
       |     |                                            v              |
       |     |        all members leave        +---------------------+   |
       |     +-------------------------------- |       Stable        | --+
       |                                       +---------------------+
       | offsets expire (offsets.retention.minutes)
       | or group explicitly deleted
       v
     +---------+
     |  Dead   |
     +---------+
```

| State | Meaning | Operational Behavior |
| :--- | :--- | :--- |
| `Empty` | Group has zero active members, though committed offsets may still exist in `__consumer_offsets`. | Transitions to `PreparingRebalance` on first `JoinGroup`, or `Dead` when offset retention expires. |
| `PreparingRebalance` | Rebalance triggered; coordinator collects `JoinGroup` requests from all remaining and new members. | Wait bounded by `rebalance.timeout.ms` (`max.poll.interval.ms`). Slow consumers stall the entire group here. |
| `CompletingRebalance` | Coordinator received `JoinGroup` from members, elected a group leader, and awaits the leader's `SyncGroup` assignment. | Also called `AwaitingSync`. Followers wait for their `SyncGroupResponse`. |
| `Stable` | All members hold valid assignments for the active `generation_id`. Normal polling and heartbeats occur. | Offset commits succeed if `(member.id, generation_id)` match current group state. |
| `Dead` | Group has no members and all offset/metadata state has been purged from coordinator memory and `__consumer_offsets`. | Any future client using the same `group.id` initializes a fresh group starting from `auto.offset.reset`. |

*(Note: Apache Kafka 3.7+ introduced KIP-848 as an early-access server-side rebalance protocol where the Group Coordinator computes assignments incrementally per member rather than waiting for all members in a global `SyncGroup` barrier. Regardless of protocol generation, understanding the classic `JoinGroup`/`SyncGroup` state machine remains essential for operating Kafka clusters.)*

---

## 2. The Poll Loop, Heartbeats, and Liveness Detection

### Inside `consumer.poll(Duration)`

`KafkaConsumer` exposes a single-threaded event loop driven by `poll(Duration timeout)`. Calling `poll()` does far more than read messages from a socket:

1. **Lazy Initialization and Rebalance Execution:** On the first call (or whenever a rebalance flag is set), `poll()` discovers the Group Coordinator, performs `JoinGroup`/`SyncGroup`, invokes `ConsumerRebalanceListener` callbacks synchronously on the caller's thread, and resolves starting offsets (`OffsetFetch` or `auto.offset.reset`).
2. **Auto-Commit Check:** If `enable.auto.commit=true` and `auto.commit.interval.ms` has elapsed since the last commit, `poll()` sends an asynchronous `OffsetCommitRequest` for offsets previously handed to the application.
3. **Prefetch Drain and Network I/O:** The internal `Fetcher` returns already-downloaded records from in-memory buffers up to `max.poll.records`, then issues asynchronous `FetchRequest`s for partitions that still have capacity so the next `poll()` finds fresh data ready.
4. **Poll Timer Reset:** `poll()` records the current timestamp (`lastPollMs`). The background heartbeat thread inspects this timestamp on every heartbeat tick.

### Liveness Timeouts: `heartbeat.interval.ms`, `session.timeout.ms`, `max.poll.interval.ms`

Prior to KIP-62 (Kafka 0.10.1), heartbeats were sent only inside `poll()`. Long batch processing caused spurious session timeouts, forcing operators to inflate `session.timeout.ms` and delaying real crash detection. Modern Kafka separates **process liveness** from **processing progress** using two distinct timers:

```text
Application Thread                         Background Heartbeat Thread              Group Coordinator
------------------                         ---------------------------              -----------------
poll() [resets lastPollMs]
  |                                        every heartbeat.interval.ms (3s)
  |-- process batch (takes 120s) -------->   checks (now - lastPollMs) < 300s ----> HeartbeatRequest (OK)
  |                                          checks (now - lastPollMs) < 300s ----> HeartbeatRequest (OK)
  |  (application thread hangs > 300s)
  |                                          (now - lastPollMs) > max.poll.interval.ms (300s)!
  |                                          stops heartbeats & sends LeaveGroup -> Evicts consumer,
  |                                                                                 triggers rebalance
```

1. **`heartbeat.interval.ms` (default `3000` ms):** Controls how frequently the background heartbeat thread wakes up to send a `HeartbeatRequest`. Always set this to **at most one-third of `session.timeout.ms`** so at least three heartbeat cycles fit inside one session window, absorbing transient GC pauses or packet drops.
2. **`session.timeout.ms` (default `45000` ms in Kafka 3.x):** Maximum interval the Group Coordinator waits without receiving a `HeartbeatRequest` before declaring a consumer crashed (e.g., `SIGKILL`, JVM OOM, network cut) and triggering a rebalance. Must fall within broker bounds `[group.min.session.timeout.ms, group.max.session.timeout.ms]` (defaults `6000` ms to `300000` ms).
3. **`max.poll.interval.ms` (default `300000` ms = 5 minutes):** Maximum allowed gap between consecutive invocations of `consumer.poll()`. If the application thread stalls (deadlock, slow downstream service, oversized batch), the background heartbeat thread detects the breach, logs a warning, proactively transmits a `LeaveGroupRequest`, and forces partition reassignment even though the JVM is still alive. Crucially, `max.poll.interval.ms` also governs the coordinator's `rebalance.timeout.ms`: during a rebalance, active consumers have up to `max.poll.interval.ms` to finish processing their current batch and invoke `poll()` to enter `JoinGroup`.

### Graceful Shutdown with `volatile` Flag and `consumer.wakeup()`

Because `KafkaConsumer` is not thread-safe, another thread (such as a JVM shutdown hook) must never call `consumer.close()` directly. Instead, `consumer.wakeup()` is the **only thread-safe method** on `KafkaConsumer`. Calling `wakeup()` sets an internal atomic flag and wakes up any blocked network `Selector.poll()` call, causing `poll()` to immediately throw an unchecked `WakeupException`.

When caught cleanly:
- Exit the `while` loop without treating `WakeupException` as a processing failure.
- In `finally`, perform a synchronous `commitSync()` (if manual commit is enabled) and invoke `consumer.close()`.
- `consumer.close()` transmits a `LeaveGroupRequest` so the coordinator immediately reassigns partitions instead of waiting `session.timeout.ms`.

### Complete Runnable Java Example: Canonical Auto-Commit Consumer with Graceful Shutdown

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.Collections;
import java.util.Properties;
import java.util.concurrent.atomic.AtomicInteger;

public class BasicAutoCommitConsumer {

    private static final Logger log = LoggerFactory.getLogger(BasicAutoCommitConsumer.class);
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "orders-events";
        String groupId = args.length > 2 ? args[2] : "orders-audit-group";

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "true");
        props.put(ConsumerConfig.AUTO_COMMIT_INTERVAL_MS_CONFIG, "5000");
        props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, "45000");
        props.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG, "3000");
        props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, "300000");

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
        final Thread mainThread = Thread.currentThread();

        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            log.info("Shutdown signal received; waking up consumer...");
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "consumer-shutdown-hook"));

        AtomicInteger processedCount = new AtomicInteger(0);

        try {
            consumer.subscribe(Collections.singletonList(topic));
            log.info("Subscribed to topic '{}' in group '{}'", topic, groupId);

            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> record : records) {
                    handleAuditRecord(record, processedCount);
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
            log.info("Consumer woken up cleanly for shutdown.");
        } catch (Exception e) {
            log.error("Fatal error in consumer poll loop", e);
        } finally {
            consumer.close(Duration.ofSeconds(10));
            log.info("Consumer closed. Total records processed: {}", processedCount.get());
        }
    }

    private static void handleAuditRecord(ConsumerRecord<String, String> record, AtomicInteger counter) {
        int total = counter.incrementAndGet();
        log.info("Audit #{}: topic={} partition={} offset={} key={} value={}",
                total, record.topic(), record.partition(), record.offset(), record.key(), record.value());
    }
}
```

---

## 3. Offset Management Internals

### How Offsets Are Stored and Interpreted

Kafka stores committed group offsets in the compacted internal topic `__consumer_offsets` (50 partitions by default). Each commit writes a record keyed by `(group.id, topic, partition)` whose value contains the committed offset, optional metadata string, and commit timestamp.

A critical semantic rule to internalize:

> **The Next-Offset Convention:** A committed offset always represents the **next offset the consumer will read**, not the last offset it processed. If a consumer processes offset `41`, it must commit `42`. Committing `41` guarantees offset `41` will be re-read on restart.

### `auto.offset.reset` Behavior

`auto.offset.reset` does **not** control normal restarts where valid committed offsets exist. It activates **only** when:
1. A new `group.id` reads a partition for the first time (no record in `__consumer_offsets`), OR
2. The previously committed offset is no longer valid on the broker (for example, log retention deleted segments up to offset `1000`, while the consumer's committed offset was `500`, causing an `OffsetOutOfRangeException`), OR
3. Committed offsets themselves expired after `offsets.retention.minutes` (default `10080` minutes = 7 days for inactive groups).

Valid settings:
- `earliest`: Resets consumer position to the partition's Log Start Offset (LSO). Use when historical replay is desired on new deployments.
- `latest` (default): Resets to the partition's Log End Offset (LEO). Only records produced after the consumer subscribes are read.
- `none`: Throws `NoOffsetForPartitionException` to the application instead of silently guessing a position. Recommended for strict financial pipelines where missing offsets signal operational misconfiguration.

### How `enable.auto.commit=true` Actually Works (And Why It Risks Both Duplication and Loss)

When `enable.auto.commit=true` (default), `KafkaConsumer` does **not** commit records as you iterate through them, nor does a separate timer commit mid-loop. Instead, on every `poll()` (and inside `close()`), the client checks whether `auto.commit.interval.ms` (default `5000` ms) has elapsed. If so, it commits the **highest offset returned by the previous `poll()` call** for each partition.

This creates two distinct failure modes:
1. **Duplicate Processing Risk:** You receive records `0..499` from `poll()`, finish processing `0..499`, and crash at `4.2` seconds before the next `poll()` commits them. On restart, another consumer re-reads `0..499`.
2. **Data Loss Risk:** You receive records `0..499` from `poll()`, hand them off to an asynchronous executor queue in memory, and immediately invoke `poll()` again after `auto.commit.interval.ms` expires. `poll()` commits offset `500` even though records `300..499` are still sitting unprocessed in memory. If the JVM crashes before workers finish, those 200 records are permanently skipped!

### Manual Commit APIs: `commitSync()` vs `commitAsync()`

Disable auto-commit (`enable.auto.commit=false`) whenever correctness matters.

| Dimension | `commitSync()` | `commitAsync()` |
| :--- | :--- | :--- |
| Blocking Behavior | Blocks the caller thread until broker `OffsetCommitResponse` arrives. | Non-blocking; queues request and returns immediately. |
| Retries | Automatically retries retriable failures (`RetriableCommitFailedException`) up to timeout. | **No automatic retries.** |
| Throughput | Lower; adds 1 network RTT stall per commit boundary. | High; pipelines offset commits with processing. |
| Failure Visibility | Throws `CommitFailedException` or `WakeupException` directly on caller thread. | Reported asynchronously via `OffsetCommitCallback.onComplete(offsets, exception)`. |

Why does `commitAsync()` refuse to retry? Consider the **Out-of-Order Commit Hazard**:
1. Batch 1 finishes (offset `100`); `commitAsync` is sent and encounters a transient broker hiccup.
2. Meanwhile, Batch 2 finishes (offset `200`); `commitAsync` is sent and **succeeds**, advancing `__consumer_offsets` to `200`.
3. If Batch 1's `commitAsync` automatically retried and succeeded afterward, it would overwrite `__consumer_offsets` **backward from `200` to `100`**, causing 100 messages to be reprocessed on the next crash!

To prevent this when implementing custom retry logic in `OffsetCommitCallback`, attach a monotonically increasing commit sequence counter and retry only if no newer commit has already been issued or acknowledged.

### Per-Partition Manual Commit

Passing an explicit `Map<TopicPartition, OffsetAndMetadata>` to `commitSync(offsets)` or `commitAsync(offsets, callback)` allows committing arbitrary checkpoints mid-batch rather than waiting for the entire `poll()` batch to finish:

```java
Map<TopicPartition, OffsetAndMetadata> checkpoint = Collections.singletonMap(
        new TopicPartition(record.topic(), record.partition()),
        new OffsetAndMetadata(record.offset() + 1, "checkpoint-v1")
);
consumer.commitSync(checkpoint);
```

---

## 4. Commit Strategies in Depth

Choosing an offset commit strategy trades throughput against duplicate window size and architectural complexity:

| Strategy | Consistency | Throughput | Reprocessing Window on Crash | Ideal Use Case |
| :--- | :--- | :--- | :--- | :--- |
| Auto Commit (`5s`) | Weak (loss possible if async; duplicates on crash) | Very High | Up to `auto.commit.interval.ms` | Ephemeral metrics, telemetry, best-effort caches |
| `commitSync()` per batch | At-Least-Once | Medium | At most 1 `poll()` batch | Standard reliable microservices with moderate traffic |
| `commitAsync()` + `commitSync()` on close/revoke | At-Least-Once | High | Last few async batches if broker fails | High-throughput pipelines prioritizing speed + safe shutdown |
| Per-message / every-N `commitSync(offsets)` | At-Least-Once | Low | `0` to `N-1` records | Expensive per-record work (e.g., ML inference, slow external calls) |
| Commit after external DB write | At-Least-Once (or Effectively-Once if offset saved in same DB txn) | Medium | `0` (same-DB txn) or 1 batch | Order processing, billing, state projections |
| Transactional (`sendOffsetsToTransaction`) | Exactly-Once (EOS) | Medium-Low | `0` (atomic rollback) | Kafka-to-Kafka stream transformations (covered in Module 4) |

### Strategy Deep Dive

1. **Auto Commit:** Never combine `enable.auto.commit=true` with multi-threaded async processing. If used, keep processing strictly synchronous inside the `poll()` loop.
2. **Synchronous Commit After Each Batch:** Simple, deterministic, zero-surprise at-least-once semantics. Tune `max.poll.records` and `linger`/batch sizing so RTT overhead stays small relative to batch processing cost.
3. **Async Commit in Loop + Sync Commit on Shutdown/Revoke:** The canonical high-throughput Kafka pattern. While looping, `commitAsync(callback)` overlaps commit I/O with fetching. Because a failed async commit will usually be superseded by the next batch's commit anyway, throughput stays high. On rebalance (`onPartitionsRevoked`) and shutdown (`finally`), `commitSync()` blocks until the final offset is durable.
4. **Per-Message / Chunked Commit:** Useful when processing a single record takes 500ms–2s. Committing every `N` records (e.g., every 25 records) inside the `for` loop shrinks the replay blast radius if the pod is killed mid-batch.
5. **Commit After External Write:** Always commit Kafka offsets **after** the external database transaction or HTTP call commits — never before. If you crash between `db.commit()` and `consumer.commitSync()`, Kafka replays the message (at-least-once), which your downstream database handles safely via idempotent upserts (`ON CONFLICT DO UPDATE`). Better still, store `(topic, partition, offset)` in a `kafka_consumer_offsets` table inside the **same local ACID transaction** as the business mutation, eliminating dual-write drift altogether.
6. **Transactional Offset Commit (EOS):** Used when consuming from Kafka, transforming, and producing back to Kafka. Covered thoroughly with full runnable code in Module 4 (`04_reliability`).

### Complete Runnable Java Example: Hybrid Async/Sync + Periodic Chunked Manual Commit

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.concurrent.atomic.AtomicLong;

public class ManualCommitConsumer {

    private static final Logger log = LoggerFactory.getLogger(ManualCommitConsumer.class);
    private static final int CHECKPOINT_EVERY_N_RECORDS = 100;
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "payment-events";
        String groupId = args.length > 2 ? args[2] : "payment-ledger-group";

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "250");

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
        final Thread mainThread = Thread.currentThread();

        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "manual-commit-shutdown"));

        Map<TopicPartition, OffsetAndMetadata> trackedOffsets = new HashMap<>();
        AtomicLong commitSequence = new AtomicLong(0);
        int recordsSinceCommit = 0;

        try {
            consumer.subscribe(Collections.singletonList(topic));

            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                if (records.isEmpty()) {
                    continue;
                }

                for (ConsumerRecord<String, String> record : records) {
                    processPayment(record);

                    TopicPartition tp = new TopicPartition(record.topic(), record.partition());
                    trackedOffsets.put(tp, new OffsetAndMetadata(record.offset() + 1, "processed"));
                    recordsSinceCommit++;

                    if (recordsSinceCommit >= CHECKPOINT_EVERY_N_RECORDS) {
                        commitAsyncWithTracking(consumer, new HashMap<>(trackedOffsets), commitSequence);
                        recordsSinceCommit = 0;
                    }
                }

                if (recordsSinceCommit > 0) {
                    commitAsyncWithTracking(consumer, new HashMap<>(trackedOffsets), commitSequence);
                    recordsSinceCommit = 0;
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
            log.info("Wakeup triggered clean shutdown.");
        } catch (Exception e) {
            log.error("Processing failed unexpectedly", e);
        } finally {
            try {
                if (!trackedOffsets.isEmpty()) {
                    consumer.commitSync(trackedOffsets);
                    log.info("Final synchronous commit completed for {} partitions.", trackedOffsets.size());
                }
            } catch (Exception commitEx) {
                log.error("Final commitSync failed during shutdown", commitEx);
            } finally {
                consumer.close(Duration.ofSeconds(10));
            }
        }
    }

    private static void commitAsyncWithTracking(
            KafkaConsumer<String, String> consumer,
            Map<TopicPartition, OffsetAndMetadata> offsetsSnapshot,
            AtomicLong sequenceGenerator) {
        final long currentSeq = sequenceGenerator.incrementAndGet();
        consumer.commitAsync(offsetsSnapshot, (committedOffsets, exception) -> {
            if (exception != null) {
                log.warn("Async commit seq={} failed (latest seq={}): {}",
                        currentSeq, sequenceGenerator.get(), exception.getMessage());
            } else {
                log.debug("Async commit seq={} succeeded for {} partitions",
                        currentSeq, committedOffsets.size());
            }
        });
    }

    private static void processPayment(ConsumerRecord<String, String> record) {
        if (record.value() == null) {
            throw new IllegalArgumentException("Unexpected tombstone on offset " + record.offset());
        }
        log.info("Settled payment key={} partition={} offset={} payloadBytes={}",
                record.key(), record.partition(), record.offset(), record.value().length());
    }
}
```

---

## 5. `ConsumerRebalanceListener`: Safe State & External Offset Management

When membership changes or partitions are added, Kafka reassigns partitions between consumers. Without a `ConsumerRebalanceListener`, an in-flight consumer can lose ownership of partition `P` right after processing 200 records from `P` that have not yet been committed, forcing the new owner to reprocess those 200 records. Even worse, if your application stores offsets in an external database instead of `__consumer_offsets`, the new owner would not know where to `seek()`!

### Callback Lifecycle (Always Runs on the `poll()` Thread)

Because all `ConsumerRebalanceListener` callbacks are invoked synchronously inside `consumer.poll()`, calling `consumer.commitSync()`, `consumer.seek()`, or accessing consumer-local collections inside these methods is completely thread-safe:

1. **`onPartitionsRevoked(Collection<TopicPartition> partitions)`:**
   - Called **before** partitions are surrendered to the Group Coordinator.
   - Under eager protocols (`RangeAssignor`, `RoundRobinAssignor`, `StickyAssignor`), `partitions` contains **all** partitions previously owned by this consumer.
   - Under cooperative protocols (`CooperativeStickyAssignor`), `partitions` contains **only** the subset being moved to another consumer.
   - **Responsibilities:** Flush any buffered domain batches, commit pending offsets (`commitSync(pendingOffsets)`), and drop local caches/state only for `partitions`!
2. **`onPartitionsAssigned(Collection<TopicPartition> partitions)`:**
   - Called **after** `SyncGroup` completes and **before** `poll()` returns any records for the newly assigned partitions.
   - **Responsibilities:** Initialize partition state stores, load saved checkpoints from external storage (e.g., PostgreSQL/checkpoint ledger), and call `consumer.seek(tp, storedOffset)` for each newly assigned partition.
3. **`onPartitionsLost(Collection<TopicPartition> partitions)`:**
   - Called in exceptional cases when partitions were already reassigned away without prior revocation (for example, `max.poll.interval.ms` expired or coordinator evicted the member).
   - **Responsibilities:** Clean up local buffers/caches **only**. Do **not** call `commitSync()` here, because the consumer's generation is already stale and committing would throw `CommitFailedException`.

### Complete Runnable Java Example: `ConsumerRebalanceListener` with Pending Offsets + External Offset Store

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRebalanceListener;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.CooperativeStickyAssignor;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.OptionalLong;
import java.util.Properties;
import java.util.concurrent.ConcurrentHashMap;

public class RebalanceSafeOffsetStoreConsumer {

    private static final Logger log = LoggerFactory.getLogger(RebalanceSafeOffsetStoreConsumer.class);
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "inventory-updates";
        String groupId = args.length > 2 ? args[2] : "inventory-projector";

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
                CooperativeStickyAssignor.class.getName());

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
        ExternalOffsetStore externalStore = new ExternalOffsetStore();
        Map<TopicPartition, OffsetAndMetadata> pendingOffsets = new HashMap<>();

        ConsumerRebalanceListener rebalanceListener = new ConsumerRebalanceListener() {
            @Override
            public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
                if (partitions.isEmpty()) {
                    return;
                }
                log.info("Partitions revoked: {}. Flushing pending offsets.", partitions);
                Map<TopicPartition, OffsetAndMetadata> revokedOffsets = new HashMap<>();
                for (TopicPartition tp : partitions) {
                    OffsetAndMetadata offset = pendingOffsets.remove(tp);
                    if (offset != null) {
                        revokedOffsets.put(tp, offset);
                        externalStore.saveOffset(groupId, tp, offset.offset());
                    }
                }
                if (!revokedOffsets.isEmpty()) {
                    consumer.commitSync(revokedOffsets);
                    log.info("Committed {} partition offsets before revoke.", revokedOffsets.size());
                }
            }

            @Override
            public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
                if (partitions.isEmpty()) {
                    return;
                }
                log.info("Partitions assigned: {}", partitions);
                for (TopicPartition tp : partitions) {
                    OptionalLong saved = externalStore.findOffset(groupId, tp);
                    if (saved.isPresent()) {
                        long resumeOffset = saved.getAsLong();
                        log.info("Seeking {} to external store offset {}", tp, resumeOffset);
                        consumer.seek(tp, resumeOffset);
                    } else {
                        log.info("No external offset found for {}; using Kafka committed/reset offset.", tp);
                    }
                }
            }

            @Override
            public void onPartitionsLost(Collection<TopicPartition> partitions) {
                log.warn("Partitions lost unexpectedly: {}. Dropping un-committed local offsets.", partitions);
                for (TopicPartition tp : partitions) {
                    pendingOffsets.remove(tp);
                }
            }
        };

        final Thread mainThread = Thread.currentThread();
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "rebalance-consumer-shutdown"));

        try {
            consumer.subscribe(Collections.singletonList(topic), rebalanceListener);

            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> record : records) {
                    TopicPartition tp = new TopicPartition(record.topic(), record.partition());
                    long nextOffset = record.offset() + 1;

                    // Atomically apply business projection and record offset in external store
                    externalStore.applyProjectionAndSaveOffset(groupId, tp, nextOffset, record.key(), record.value());
                    pendingOffsets.put(tp, new OffsetAndMetadata(nextOffset));
                }

                if (!pendingOffsets.isEmpty()) {
                    consumer.commitAsync(new HashMap<>(pendingOffsets), (offsets, ex) -> {
                        if (ex != null) {
                            log.warn("Background Kafka offset sync failed: {}", ex.getMessage());
                        }
                    });
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
            log.info("Shutdown wakeup received.");
        } finally {
            try {
                if (!pendingOffsets.isEmpty()) {
                    consumer.commitSync(pendingOffsets);
                }
            } finally {
                consumer.close(Duration.ofSeconds(10));
            }
        }
    }

    static final class ExternalOffsetStore {
        private final Map<String, Long> committedOffsets = new ConcurrentHashMap<>();
        private final Map<String, String> materializedView = new ConcurrentHashMap<>();

        void applyProjectionAndSaveOffset(String groupId, TopicPartition tp, long nextOffset, String key, String value) {
            if (key != null) {
                materializedView.put(key, value);
            }
            committedOffsets.put(keyFor(groupId, tp), nextOffset);
        }

        void saveOffset(String groupId, TopicPartition tp, long nextOffset) {
            committedOffsets.put(keyFor(groupId, tp), nextOffset);
        }

        OptionalLong findOffset(String groupId, TopicPartition tp) {
            Long offset = committedOffsets.get(keyFor(groupId, tp));
            return offset == null ? OptionalLong.empty() : OptionalLong.of(offset);
        }

        private String keyFor(String groupId, TopicPartition tp) {
            return groupId + "|" + tp.topic() + "|" + tp.partition();
        }
    }
}
```

---

## 6. Partition Assignment Strategies

The Group Leader determines how partitions map to consumers using `partition.assignment.strategy` (`List<String>` of assignor class names). Choosing the wrong strategy causes severe load imbalance or prolonged stop-the-world pauses.

Consider a consumer group with two consumers `C1` and `C2` subscribed to two topics: `orders` (`P0, P1, P2`) and `payments` (`P0, P1, P2`).

### 1. `RangeAssignor` (Default)

Operates **independently per topic**: sorts partitions `[0, 1, 2]` and consumers `[C1, C2]`, calculates `partitionsPerConsumer = 3 / 2 = 1` with remainder `1`, and gives the extra partition to the first consumer (`C1`).

```text
orders   -> C1: [orders-0, orders-1],   C2: [orders-2]
payments -> C1: [payments-0, payments-1], C2: [payments-2]

Total: C1 holds 4 partitions; C2 holds 2 partitions!
```

With 20 multi-partition topics where `P % N != 0`, `C1` receives 20 extra partitions while `C2` sits underutilized.

### 2. `RoundRobinAssignor`

Flattens **all** partitions across **all** subscribed topics into a sorted global list `[orders-0, orders-1, orders-2, payments-0, payments-1, payments-2]` and deals them cyclically across `[C1, C2]`:

```text
C1: [orders-0, orders-2, payments-1]  (3 partitions)
C2: [orders-1, payments-0, payments-2] (3 partitions)
```

Produces even distribution when all consumers subscribe to identical topics, but causes unnecessary partition churn during rebalances and uses the **eager** stop-the-world protocol.

### 3. `StickyAssignor`

Satisfies two ranked objectives: (1) distribute partitions evenly (max difference `<= 1`), and (2) maximize retention of existing partition ownership across rebalances. If `C3` joins `C1` and `C2`, `StickyAssignor` steals only 1 partition from `C1` and 1 from `C2` rather than reshuffling everything. However, `StickyAssignor` still uses the **Eager** rebalance protocol: every consumer must revoke all partitions before receiving its new assignment.

### 4. `CooperativeStickyAssignor` (Recommended for Production)

Built on **KIP-429 (Incremental Cooperative Rebalancing)**, `CooperativeStickyAssignor` preserves sticky balance while eliminating global stop-the-world pauses.

#### Eager vs. Incremental Cooperative Protocol

```text
EAGER REBALANCE (Range / RoundRobin / Sticky):
  [C1: P0, P1, P2] [C2: P3, P4, P5]   (C3 joins)
  1. BOTH C1 and C2 revoke ALL partitions -> 0% group throughput during rebalance!
  2. JoinGroup + SyncGroup assigns [C1: P0, P1] [C2: P3, P4] [C3: P2, P5]

INCREMENTAL COOPERATIVE REBALANCE (CooperativeStickyAssignor):
  [C1: P0, P1, P2] [C2: P3, P4, P5]   (C3 joins)
  Turn 1:
    - C1 & C2 declare owned partitions in JoinGroup metadata.
    - Leader sees P2 & P5 should move to C3, so it omits ONLY P2 & P5 from C1 & C2's assignment.
    - C1 keeps consuming P0, P1 uninterrupted! C2 keeps consuming P3, P4 uninterrupted!
    - C1 revokes ONLY P2; C2 revokes ONLY P5.
  Turn 2:
    - Consumers immediately trigger second JoinGroup; C3 receives P2, P5.
```

Configuration in Java or `.properties`:

```properties
partition.assignment.strategy=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

**Rolling Upgrade Caveat:** Never switch directly from `RangeAssignor` to `CooperativeStickyAssignor` in a single deployment if old and new consumer instances coexist during a rolling restart—mixing `EAGER` and `COOPERATIVE` protocols throws `InconsistentGroupProtocolException`. Perform a **two-step rolling upgrade**:
1. Deploy `RangeAssignor,CooperativeStickyAssignor` (or `StickyAssignor,CooperativeStickyAssignor`): consumers still negotiate `EAGER` while supporting `CooperativeStickyAssignor`.
2. Deploy `CooperativeStickyAssignor` alone: all consumers safely upgrade to `COOPERATIVE` protocol with zero downtime.

---

## 7. Seeking, Replay, and Manual Partition Assignment

### Offset Seeking APIs

Seeking adjusts the consumer's in-memory fetch offset for the next `poll()` without writing to `__consumer_offsets` until you commit:

- `consumer.seek(TopicPartition tp, long offset)`: Jump to an exact offset. Note that `seek()` requires the consumer to **already be assigned** `tp` (either via `assign()` or after `subscribe()` completes assignment inside `poll()` or `onPartitionsAssigned()`).
- `consumer.seekToBeginning(Collection<TopicPartition> partitions)`: Moves fetch position to each partition's Log Start Offset (passing `Collections.emptyList()` seeks all currently assigned partitions).
- `consumer.seekToEnd(Collection<TopicPartition> partitions)`: Skips all unread messages up to the Log End Offset.

### Timestamp-Based Seeking with `offsetsForTimes()`

To replay events starting from a specific point in time (e.g., recovering from a downstream bug deployed 2 hours ago), use `offsetsForTimes(Map<TopicPartition, Long> timestampsToSearch)`. Brokers binary-search each segment's `.timeindex` file and return the **first offset whose message timestamp is greater than or equal to the requested timestamp**.

Important edge case: if a partition contains no record with `timestamp >= targetTimestamp`, the map value (`OffsetAndTimestamp`) for that partition is **`null`**. Always handle `null` by calling `seekToEnd()` for that partition so you don't hit a `NullPointerException` or accidentally stay at an old offset.

### Manual Assignment (`assign()`) vs. Group Subscription (`subscribe()`)

| Feature | `consumer.subscribe(...)` | `consumer.assign(...)` |
| :--- | :--- | :--- |
| Group Coordinator Involvement | Full (`JoinGroup`, `SyncGroup`, heartbeats) | **None** — bypasses coordinator completely |
| Automatic Rebalancing | Yes — reacts to member join/crash & partition changes | **No** — static partition list controlled by application |
| `ConsumerRebalanceListener` | Invoked on partition changes | Never invoked |
| Offset Commits (`commitSync`) | Allowed (when `group.id` is configured) | Allowed if `group.id` is set, or skipped for stateless reads |
| Typical Use Cases | Scalable microservices, dynamic worker pools | Bounded replay jobs, custom Raft/leader sharding, partition inspection tools |

`subscribe()` and `assign()` are **mutually exclusive** on a `KafkaConsumer` instance—invoking both throws `IllegalStateException`.

### Complete Runnable Java Example: Bounded Timestamp Replay Tool Using `assign()` + `offsetsForTimes()`

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndTimestamp;
import org.apache.kafka.common.PartitionInfo;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.time.Instant;
import java.time.temporal.ChronoUnit;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Properties;

public class TimestampReplayAndSeekTool {

    private static final Logger log = LoggerFactory.getLogger(TimestampReplayAndSeekTool.class);

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "orders-events";
        long lookbackMinutes = args.length > 2 ? Long.parseLong(args[2]) : 60L;

        Instant replayStart = Instant.now().minus(lookbackMinutes, ChronoUnit.MINUTES);
        long startTimestampMs = replayStart.toEpochMilli();

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        // No group.id needed for stateless manual assignment replay
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        props.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");

        try (KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props)) {
            List<PartitionInfo> partitionInfos = consumer.partitionsFor(topic);
            if (partitionInfos == null || partitionInfos.isEmpty()) {
                log.warn("Topic '{}' not found or has zero partitions.", topic);
                return;
            }

            List<TopicPartition> partitions = new ArrayList<>();
            Map<TopicPartition, Long> timestampsToSearch = new HashMap<>();
            for (PartitionInfo info : partitionInfos) {
                TopicPartition tp = new TopicPartition(topic, info.partition());
                partitions.add(tp);
                timestampsToSearch.put(tp, startTimestampMs);
            }

            // Manual partition assignment: zero coordinator overhead, no rebalances
            consumer.assign(partitions);

            Map<TopicPartition, Long> endOffsets = consumer.endOffsets(partitions);
            Map<TopicPartition, OffsetAndTimestamp> foundOffsets = consumer.offsetsForTimes(timestampsToSearch);

            List<TopicPartition> activePartitions = new ArrayList<>();
            for (TopicPartition tp : partitions) {
                OffsetAndTimestamp match = foundOffsets.get(tp);
                long endOffset = endOffsets.getOrDefault(tp, 0L);

                if (match != null && match.offset() < endOffset) {
                    consumer.seek(tp, match.offset());
                    activePartitions.add(tp);
                    log.info("Seeking {} to offset {} (ts={}), bounding endOffset={}",
                            tp, match.offset(), Instant.ofEpochMilli(match.timestamp()), endOffset);
                } else {
                    consumer.seekToEnd(List.of(tp));
                    log.info("No records since {} in {}; skipping partition.", replayStart, tp);
                }
            }

            long replayed = 0;
            while (!activePartitions.isEmpty()) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> record : records) {
                    TopicPartition tp = new TopicPartition(record.topic(), record.partition());
                    long targetEnd = endOffsets.get(tp);
                    if (record.offset() < targetEnd) {
                        replayed++;
                        log.info("Replay partition={} offset={} ts={} key={} value={}",
                                record.partition(), record.offset(),
                                Instant.ofEpochMilli(record.timestamp()), record.key(), record.value());
                    }
                }

                activePartitions.removeIf(tp -> consumer.position(tp) >= endOffsets.get(tp));
            }
            log.info("Bounded replay finished. Replayed {} records since {}.", replayed, replayStart);
        }
    }
}
```

---

## 8. Multi-Threaded Consumer Patterns

### Why `KafkaConsumer` Is NOT Thread-Safe

Internally, `KafkaConsumer` enforces single-thread ownership via `acquire()` and `release()` checks around a thread ID guard (`currentThread.get()`). If two threads invoke `poll()`, `commitSync()`, `seek()`, or `close()` concurrently on the same `KafkaConsumer`, it immediately throws `ConcurrentModificationException`. The sole exception is `consumer.wakeup()`.

### Pattern 1: Consumer-Per-Thread (Thread-Per-Partition Scaling)

Run `N` worker threads where each thread owns a dedicated `KafkaConsumer` instance sharing the same `group.id` (or statically assigning disjoint partitions via `assign()`).

- **Advantages:** Simple mental model, strict per-partition ordering, zero shared offset state, clean failure isolation.
- **Disadvantages:** Concurrency is hard-capped by the topic's partition count `P`. Each consumer opens separate TCP sockets to brokers and maintains independent fetch buffers. If one message takes 10 seconds to process, reducing `max.poll.records` helps, but processing still blocks `poll()`.

### Pattern 2: Single Consumer Poll Loop + Worker `ExecutorService` with `pause()` / `resume()`

When processing involves slow network I/O (external REST calls, LLM inference, remote DB RPCs) and you need higher concurrency than `P` or want to keep `poll()` cycling rapidly:

**The Critical Trap:** If you dispatch individual records from a `poll()` batch straight into an `ExecutorService`, worker threads finish out of order. Suppose `offset 101` finishes before `offset 100`. Committing `102` when `100` later fails silently **loses** offset `100`!

**The Safe Architecture:**
1. Group polled records by `TopicPartition` and submit each partition's work as sequential tasks (preserving per-partition ordering) OR track completed offsets in an ordered per-partition completion ledger, committing **only the highest contiguous completed offset**.
2. Call `consumer.pause(partitions)` whenever queued tasks exceed a backpressure threshold, and continue calling `consumer.poll(Duration.ofMillis(100))` on the main loop! While paused, `poll()` returns zero records for paused partitions, **resets `lastPollMs` so `max.poll.interval.ms` never fires**, and keeps background heartbeats flowing!
3. Once worker queues drain below the low-water mark, call `consumer.resume(partitions)` and commit completed contiguous offsets on the main consumer thread.

### Complete Runnable Java Example: Single Consumer + Worker Thread Pool with `pause()`/`resume()` and Contiguous Offset Commits

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRebalanceListener;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.CooperativeStickyAssignor;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class PausedWorkerPoolConsumer {

    private static final Logger log = LoggerFactory.getLogger(PausedWorkerPoolConsumer.class);
    private static final int MAX_INFLIGHT_PARTITIONS = 8;
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "webhook-events";
        String groupId = args.length > 2 ? args[2] : "webhook-dispatcher-group";

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "100");
        props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
                CooperativeStickyAssignor.class.getName());

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
        ExecutorService workers = Executors.newFixedThreadPool(8);

        Map<TopicPartition, CompletableFuture<Long>> activeTasks = new HashMap<>();
        Map<TopicPartition, OffsetAndMetadata> completedOffsets = new ConcurrentHashMap<>();
        Set<TopicPartition> pausedPartitions = new HashSet<>();

        ConsumerRebalanceListener listener = new ConsumerRebalanceListener() {
            @Override
            public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
                for (TopicPartition tp : partitions) {
                    CompletableFuture<Long> task = activeTasks.remove(tp);
                    if (task != null) {
                        try {
                            long lastOffset = task.join();
                            completedOffsets.put(tp, new OffsetAndMetadata(lastOffset + 1));
                        } catch (Exception ex) {
                            log.warn("Task failed while revoking {}: {}", tp, ex.getMessage());
                        }
                    }
                    pausedPartitions.remove(tp);
                }
                commitReadyOffsets(consumer, completedOffsets, partitions);
            }

            @Override
            public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
                log.info("Assigned partitions to worker pool consumer: {}", partitions);
            }
        };

        final Thread mainThread = Thread.currentThread();
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "worker-pool-shutdown"));

        try {
            consumer.subscribe(Collections.singletonList(topic), listener);

            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));

                for (TopicPartition tp : records.partitions()) {
                    List<ConsumerRecord<String, String>> partitionBatch = records.records(tp);
                    if (partitionBatch.isEmpty()) {
                        continue;
                    }

                    // Dispatch per-partition batch sequentially to preserve per-partition order
                    CompletableFuture<Long> future = CompletableFuture.supplyAsync(() -> {
                        long lastProcessedOffset = -1L;
                        for (ConsumerRecord<String, String> record : partitionBatch) {
                            dispatchWebhook(record);
                            lastProcessedOffset = record.offset();
                        }
                        return lastProcessedOffset;
                    }, workers);

                    activeTasks.put(tp, future);
                    pausedPartitions.add(tp);
                }

                // Pause any partition whose batch is still executing on worker pool
                if (!pausedPartitions.isEmpty()) {
                    consumer.pause(pausedPartitions);
                }

                // Check completed tasks on the main poll thread and resume partitions safely
                List<TopicPartition> finished = new ArrayList<>();
                for (Map.Entry<TopicPartition, CompletableFuture<Long>> entry : activeTasks.entrySet()) {
                    if (entry.getValue().isDone()) {
                        TopicPartition tp = entry.getKey();
                        finished.add(tp);
                        try {
                            long lastOffset = entry.getValue().join();
                            if (lastOffset >= 0) {
                                completedOffsets.put(tp, new OffsetAndMetadata(lastOffset + 1));
                            }
                        } catch (Exception taskEx) {
                            log.error("Async batch failed on partition {}; will seek/replay or halt.", tp, taskEx);
                        }
                    }
                }

                if (!finished.isEmpty()) {
                    for (TopicPartition tp : finished) {
                        activeTasks.remove(tp);
                        pausedPartitions.remove(tp);
                    }
                    consumer.resume(finished);
                    commitReadyOffsets(consumer, completedOffsets, finished);
                }

                if (activeTasks.size() >= MAX_INFLIGHT_PARTITIONS) {
                    Thread.sleep(25);
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        } finally {
            for (Map.Entry<TopicPartition, CompletableFuture<Long>> entry : activeTasks.entrySet()) {
                try {
                    long lastOffset = entry.getValue().join();
                    if (lastOffset >= 0) {
                        completedOffsets.put(entry.getKey(), new OffsetAndMetadata(lastOffset + 1));
                    }
                } catch (Exception ignored) {
                }
            }
            if (!completedOffsets.isEmpty()) {
                try {
                    consumer.commitSync(completedOffsets);
                } catch (Exception ex) {
                    log.error("Final commit failed", ex);
                }
            }
            workers.shutdown();
            try {
                workers.awaitTermination(10, TimeUnit.SECONDS);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            consumer.close(Duration.ofSeconds(10));
        }
    }

    private static void commitReadyOffsets(
            KafkaConsumer<String, String> consumer,
            Map<TopicPartition, OffsetAndMetadata> completedOffsets,
            Collection<TopicPartition> partitionsToCommit) {
        Map<TopicPartition, OffsetAndMetadata> slice = new HashMap<>();
        for (TopicPartition tp : partitionsToCommit) {
            OffsetAndMetadata offset = completedOffsets.remove(tp);
            if (offset != null) {
                slice.put(tp, offset);
            }
        }
        if (!slice.isEmpty()) {
            consumer.commitSync(slice);
            log.info("Committed contiguous worker offsets: {}", slice);
        }
    }

    private static void dispatchWebhook(ConsumerRecord<String, String> record) {
        try {
            Thread.sleep(15); // Simulates remote HTTP webhook latency
            log.info("Dispatched webhook partition={} offset={} key={}",
                    record.partition(), record.offset(), record.key());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Worker interrupted", e);
        }
    }
}
```

---

## 9. Dead Letter Queue (DLQ) and Non-Blocking Retry Topics

### Handling Failures Without Blocking Partitions

If a malformed or unprocessable record triggers an uncaught exception or enters an infinite retry loop inside `poll()`, the partition freezes indefinitely, consumer lag spikes, and eventually `max.poll.interval.ms` expires—causing a rebalance storm that bounces the poison pill across every consumer in the group.

Production pipelines classify errors into two categories:
1. **Non-Retriable / Poison Records:** Schema validation failures, malformed JSON/Avro, missing mandatory business keys, `SerializationException`. Retrying will never succeed. Route immediately to `<topic>-dlq` (or `<topic>.DLT`).
2. **Transient Errors:** Downstream database timeout, HTTP `429`/`503`, temporary network blip. Retry a bounded number of times with backoff; if retries are exhausted, route to DLQ.

### DLQ Mechanics and Retry Topic Topology

When routing a record to a DLQ:
1. Preserve the **raw key and value byte payloads** (do not re-serialize if deserialization failed).
2. Attach diagnostic headers (`x-dlq-original-topic`, `x-dlq-original-partition`, `x-dlq-original-offset`, `x-dlq-exception-class`, `x-dlq-exception-message`, `x-dlq-failed-at`).
3. **Synchronously await** the DLQ producer acknowledgment (`dlqProducer.send(dlqRecord).get()`) **before** committing the original source partition offset. Never lose a failed record!

For high-throughput pipelines where sleeping inside the main consumer for transient retries would stall healthy messages, use **Non-Blocking Retry Topics**:

```text
orders-events
   |--(transient failure)--> orders-events-retry-1 (10s delay)
                                 |--(still failing)--> orders-events-retry-2 (60s delay)
                                                           |--(exhausted)--> orders-events-dlq
```

Each retry consumer inspects a `x-retry-execute-at` timestamp header, pauses its assigned partition if the target time is still in the future (continuing `poll()` safely inside `max.poll.interval.ms`), and executes when the clock crosses `executeAt`. Meanwhile, a dedicated **DLQ Consumer** monitors `orders-events-dlq` to emit PagerDuty/Slack alerts, persist incidents into an ops dashboard, or trigger controlled replay after a bug fix.

### Spring Kafka Automation (`DefaultErrorHandler` + `DeadLetterPublishingRecoverer`)

When using Spring Kafka (`org.springframework.kafka:spring-kafka`), `DefaultErrorHandler` paired with `DeadLetterPublishingRecoverer` automates bounded retries, backoff, header enrichment, DLQ publishing (`<topic>.DLT`), and offset commit:

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler(KafkaOperations<Object, Object> template) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
            template,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition())
    );
    ExponentialBackOff backOff = new ExponentialBackOff(1000L, 2.0);
    backOff.setMaxInterval(10_000L);
    backOff.setMaxAttempts(3);

    DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);
    handler.addNotRetryableExceptions(IllegalArgumentException.class, DeserializationException.class);
    return handler;
}
```

### Complete Runnable Java Example: Pure `kafka-clients` DLQ Consumer with Raw Byte Protection

```java
package com.kafka.curriculum.consumers;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.ByteArrayDeserializer;
import org.apache.kafka.common.serialization.ByteArraySerializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.time.Instant;
import java.util.Collections;
import java.util.Map;
import java.util.Properties;

public class DeadLetterQueueConsumer {

    private static final Logger log = LoggerFactory.getLogger(DeadLetterQueueConsumer.class);
    private static final int MAX_RETRIES = 3;
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String sourceTopic = args.length > 1 ? args[1] : "orders-events";
        String dlqTopic = sourceTopic + "-dlq";
        String groupId = args.length > 2 ? args[2] : "orders-processor-dlq-group";

        Properties consumerProps = new Properties();
        consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        // ByteArrayDeserializer prevents poison-byte crashes inside poll()
        consumerProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, ByteArrayDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, ByteArrayDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        consumerProps.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        consumerProps.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "50");

        Properties producerProps = new Properties();
        producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, ByteArraySerializer.class.getName());
        producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, ByteArraySerializer.class.getName());
        producerProps.put(ProducerConfig.ACKS_CONFIG, "all");
        producerProps.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");

        KafkaConsumer<byte[], byte[]> consumer = new KafkaConsumer<>(consumerProps);
        KafkaProducer<byte[], byte[]> dlqProducer = new KafkaProducer<>(producerProps);

        final Thread mainThread = Thread.currentThread();
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "dlq-consumer-shutdown"));

        try {
            consumer.subscribe(Collections.singletonList(sourceTopic));
            log.info("Consuming '{}' with DLQ target '{}'", sourceTopic, dlqTopic);

            while (running) {
                ConsumerRecords<byte[], byte[]> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<byte[], byte[]> record : records) {
                    processWithRetriesOrDlq(record, dlqProducer, dlqTopic);

                    // Commit only after record succeeds OR is durably persisted to DLQ
                    Map<TopicPartition, OffsetAndMetadata> offsetToCommit = Collections.singletonMap(
                            new TopicPartition(record.topic(), record.partition()),
                            new OffsetAndMetadata(record.offset() + 1)
                    );
                    consumer.commitSync(offsetToCommit);
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
            log.info("DLQ consumer woken up for shutdown.");
        } finally {
            dlqProducer.flush();
            dlqProducer.close(Duration.ofSeconds(10));
            consumer.close(Duration.ofSeconds(10));
        }
    }

    private static void processWithRetriesOrDlq(
            ConsumerRecord<byte[], byte[]> record,
            KafkaProducer<byte[], byte[]> dlqProducer,
            String dlqTopic) {
        Exception lastFailure = null;

        for (int attempt = 1; attempt <= MAX_RETRIES; attempt++) {
            try {
                validateAndApplyOrder(record);
                return;
            } catch (PermanentValidationException permanent) {
                log.warn("Permanent error on offset {}; routing immediately to DLQ: {}",
                        record.offset(), permanent.getMessage());
                publishToDlq(record, dlqProducer, dlqTopic, permanent);
                return;
            } catch (Exception transientEx) {
                lastFailure = transientEx;
                log.warn("Attempt {}/{} failed for offset {}: {}",
                        attempt, MAX_RETRIES, record.offset(), transientEx.getMessage());
                sleepBackoff(attempt * 200L);
            }
        }

        log.error("Exhausted {} retries for offset {}; routing to DLQ '{}'",
                MAX_RETRIES, record.offset(), dlqTopic, lastFailure);
        publishToDlq(record, dlqProducer, dlqTopic, lastFailure);
    }

    private static void validateAndApplyOrder(ConsumerRecord<byte[], byte[]> record) {
        if (record.value() == null || record.value().length == 0) {
            throw new PermanentValidationException("Empty payload at offset " + record.offset());
        }
        String payload = new String(record.value(), StandardCharsets.UTF_8);
        if (!payload.startsWith("{") || !payload.contains("orderId")) {
            throw new PermanentValidationException("Malformed order JSON payload: " + payload);
        }
        if (payload.contains("SIMULATE_TRANSIENT_FAILURE")) {
            throw new IllegalStateException("Downstream order database temporarily unavailable");
        }
        log.info("Processed valid order offset={} payload={}", record.offset(), payload);
    }

    private static void publishToDlq(
            ConsumerRecord<byte[], byte[]> original,
            KafkaProducer<byte[], byte[]> dlqProducer,
            String dlqTopic,
            Exception cause) {
        ProducerRecord<byte[], byte[]> dlqRecord =
                new ProducerRecord<>(dlqTopic, original.key(), original.value());

        original.headers().forEach(dlqRecord.headers()::add);
        dlqRecord.headers().add("x-dlq-original-topic", original.topic().getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-original-partition",
                Integer.toString(original.partition()).getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-original-offset",
                Long.toString(original.offset()).getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-exception-class",
                cause.getClass().getName().getBytes(StandardCharsets.UTF_8));
        String msg = cause.getMessage() != null ? cause.getMessage() : "unknown";
        dlqRecord.headers().add("x-dlq-exception-message", msg.getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-failed-at",
                Instant.now().toString().getBytes(StandardCharsets.UTF_8));

        try {
            // Synchronous get() guarantees DLQ durability before source offset commits
            dlqProducer.send(dlqRecord).get();
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException("Interrupted while sending record to DLQ", e);
        } catch (Exception e) {
            throw new IllegalStateException("Failed to persist record to DLQ topic " + dlqTopic, e);
        }
    }

    private static void sleepBackoff(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    static final class PermanentValidationException extends RuntimeException {
        PermanentValidationException(String message) {
            super(message);
        }
    }
}
```

---

## 10. Consumer Performance Tuning

Tuning a Kafka consumer balances **network/broker efficiency (throughput)** against **end-to-end delivery delay (latency)** and **rebalance stability**.

### Fetch Pipeline Controls

1. **`fetch.min.bytes` (default `1` byte):**
   - Minimum payload volume the broker accumulates across all requested partitions in a `FetchRequest` before sending the `FetchResponse`.
   - With default `1`, the broker responds immediately as soon as a single message arrives—optimizing for low latency at the cost of tiny network packets and frequent round trips.
   - Increasing to `65536` (64 KB) or `1048576` (1 MB) forces the broker to batch bytes across partitions, dramatically cutting broker CPU usage, network syscalls, and consumer wakeups during steady high-volume streams.

2. **`fetch.max.wait.ms` (default `500` ms):**
   - Upper time limit the broker waits if `fetch.min.bytes` has not yet accumulated.
   - Whichever triggers first—`fetch.min.bytes` satisfied OR `fetch.max.wait.ms` elapsed—causes the broker to reply immediately. Never set `fetch.max.wait.ms` higher than your application's `poll()` latency budget or close to `session.timeout.ms`.

3. **`max.partition.fetch.bytes` (default `1048576` = 1 MB) & `fetch.max.bytes` (default `52428800` = 50 MB):**
   - `max.partition.fetch.bytes` caps data returned per partition in a single fetch; `fetch.max.bytes` caps the entire `FetchResponse` across all partitions from one broker.
   - If a single record exceeds `max.partition.fetch.bytes` (provided it is within broker `message.max.bytes`), Kafka automatically relaxes the cap for that single record so progress never stalls.
   - Raise `max.partition.fetch.bytes` when a single consumer handles only a few high-volume partitions; keep bounded if one consumer handles hundreds of partitions to avoid JVM heap spikes during `poll()`.

4. **`max.poll.records` (default `500`):**
   - Caps how many records `poll()` hands back to your code from already-fetched buffers. **Does not affect broker network batching (`fetch.min.bytes` / `fetch.max.bytes`).**
   - Always size `max.poll.records * average_processing_time_per_record << max.poll.interval.ms`. For example, if each record triggers a 200ms database call, 500 records take `100s`; drop `max.poll.records` to `50` (`10s` per batch) to prevent rebalance timeouts and keep offset commit windows compact.

5. **`receive.buffer.bytes` (default `65536` = 64 KB):**
   - TCP socket `SO_RCVBUF`. Setting `-1` delegates sizing to the OS TCP auto-tuner. Increase (`262144` or `1048576`) when consuming across high-latency cross-AZ or cross-region links (high bandwidth-delay product).

### Tuning Profiles by Workload

| Workload Profile | `fetch.min.bytes` | `fetch.max.wait.ms` | `max.poll.records` | `max.partition.fetch.bytes` |
| :--- | :--- | :--- | :--- | :--- |
| Ultra-Low Latency (<20ms SLA) | `1` | `50`–`100` | `100`–`500` | `1048576` (1 MB) |
| High-Throughput Batch ETL / Analytics | `1048576` (1 MB) | `500`–`1000` | `2000`–`5000` | `4194304` (4 MB) |
| Heavy Per-Record Processing (DB / External API) | `1`–`16384` | `500` | `20`–`100` | `1048576` (1 MB) |

---

## 11. Compiling and Running the Examples Locally

1. Start the single-node KRaft broker from the root `infrastructure/kafka/README.md` (`docker-compose up -d`).
2. Create the sample topics with multiple partitions so you can observe group rebalancing and partition assignment across multiple consumer instances:

```bash
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic orders-events --partitions 4 --replication-factor 1
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic orders-events-dlq --partitions 4 --replication-factor 1
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic payment-events --partitions 4 --replication-factor 1
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic inventory-updates --partitions 4 --replication-factor 1
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --create --topic webhook-events --partitions 4 --replication-factor 1
```

3. Build with Maven (`mvn compile`) and run any example class directly:

```bash
mvn exec:java -Dexec.mainClass="com.kafka.curriculum.consumers.ManualCommitConsumer" -Dexec.args="localhost:9092 payment-events payment-ledger-group"
```

4. Launch a second instance of `RebalanceSafeOffsetStoreConsumer` in a separate terminal to watch `CooperativeStickyAssignor` transfer half of the partitions without interrupting consumption on retained partitions, then stop it with `Ctrl+C` to observe `WakeupException` graceful shutdown and final `commitSync()`.
