# Module 4: Kafka Reliability, Durability, and Exactly-Once Semantics

Distributed messaging systems fail in partial, subtle ways: brokers lose power while dirty pages sit in the OS page cache, network packets drop after a broker appends a batch but before its acknowledgment reaches the producer, garbage collection pauses freeze a producer long enough for a new instance to replace it, and malformed payloads crash consumer deserializers. Achieving production-grade reliability in Apache Kafka requires reasoning jointly across **broker replication**, **producer acknowledgment and fencing**, **consumer commit discipline**, **idempotent or transactional state updates**, and **lag/poison-pill observability**.

This module covers the mathematical and protocol foundations of Kafka durability, delivery semantics, Exactly-Once Semantics (EOS) internals, end-to-end transactional read-process-write pipelines, application-level idempotency, replication watermarks (`LEO`, `HWM`, `LSO`), unclean leader election, message loss prevention, lag monitoring, and poison-pill resilience—paired with complete, runnable Java implementations.

## Prerequisites and Project Dependencies

All Java implementations target Java 17+ and `org.apache.kafka:kafka-clients:3.7.0` (compatible with Kafka `3.4+` brokers):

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

## 1. Durability Guarantees: The Math and Tradeoff Triangle

Kafka durability is never governed by a single flag. It emerges from the mathematical intersection of three settings:

1. **`replication.factor` (`RF`):** Total number of broker replicas storing copies of each partition (1 Leader + `RF - 1` Followers).
2. **`min.insync.replicas` (`minISR`):** Minimum number of replicas in the **In-Sync Replicas (ISR)** set that must durably accept a write before the leader acknowledges a producer running with `acks=all`.
3. **Producer `acks`:** How many replicas must confirm receipt before `producer.send()` succeeds (`0`, `1`, or `all`/`-1`).

### Failure Tolerance Math

With `acks=all`, `RF` replicas, and `minISR` required in-sync acknowledgments:

- **Write availability tolerance:** The partition continues accepting writes as long as `ISR_size >= minISR`. Therefore, the cluster can tolerate at most:
  ```text
  Max Simultaneous Broker Failures While Still Writable = RF - minISR
  ```
- **Data durability margin:** Every acknowledged record exists on at least `minISR` independent brokers. Even if `minISR - 1` of those replicas fail simultaneously, at least one surviving broker still holds every committed record.

Consider the four canonical production combinations for a 3-broker (or 3+ AZ) cluster:

| `RF` | `minISR` | `acks` | Max Broker Failures (Writable) | Committed Data Lost on 1 Crash? | Behavior When 2 Brokers Fail |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `3` | `1` | `all` | `2` | **Possible** (if leader dies immediately after local write before replication, or ISR shrank to 1) | Writes still succeed onto single surviving replica (unsafe!) |
| `3` | `2` | `all` | `1` | **No** (committed record is on >= 2 brokers across racks/AZs) | Partition rejects writes with `NotEnoughReplicasException`; zero committed data lost |
| `3` | `3` | `all` | `0` | **No** | Even **1** routine broker restart halts all writes across the cluster! |
| `3` | `2` | `1` | `1` (ignored by `acks=1`) | **Yes** (`acks=1` ignores `minISR` and replies before followers fetch) | Same risk on single leader crash |

### The Production Gold Standard

```properties
# Broker / Topic Level
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false

# Producer Level
acks=all
enable.idempotence=true
retries=2147483647
delivery.timeout.ms=120000
max.in.flight.requests.per.connection=5
```

Why `RF=3, minISR=2, acks=all` is standard:
- Tolerates 1 unplanned broker crash **or** 1 planned rolling broker restart without losing write availability.
- Guarantees every acknowledged record resides on at least 2 independent disks/hosts (and across 2 Availability Zones when `broker.rack` is configured).
- Rejects writes (`NotEnoughReplicasException`) if 2 out of 3 replicas fail simultaneously rather than risking silent split-brain or single-copy loss.

### The Distributed Systems Tradeoff Triangle

```text
                        DURABILITY
             (acks=all, RF=3, minISR=2, EOS)
                         /\
                        /  \
                       /    \
                      /      \
                     /________\
       THROUGHPUT /              AVAILABILITY
     LOW LATENCY             (acks=1, minISR=1,
   (acks=0, async,          unclean.election=true)
   batching/linger)
```

- **Durability vs. Latency/Throughput:** `acks=0` yields single-millisecond latency and saturates NIC bandwidth, but loses packets silently. `acks=all` waits for the slowest in-sync follower's fetch round-trip (`+1–5 ms` across AZs), and transactions add 2PC coordinator round-trips.
- **Durability vs. Availability:** Setting `min.insync.replicas=2` and `unclean.leader.election.enable=false` explicitly sacrifices availability (returning `NotEnoughReplicasException` or `LeaderNotAvailableException` during catastrophic multi-broker outages) so committed data is never lost or diverged.

---

## 2. Delivery Semantics

Every distributed streaming pipeline operates under one of three delivery guarantees:

| Semantic | Formal Guarantee | Producer Recipe | Consumer Recipe | Latency / Cost |
| :--- | :--- | :--- | :--- | :--- |
| **At-Most-Once** | Messages delivered 0 or 1 times. **Possible loss, zero duplicates.** | `acks=0` (fire-and-forget) or `retries=0` | Commit offset (`commitSync()`) **before** processing record (or async handoff under auto-commit) | Lowest latency, lowest overhead |
| **At-Least-Once** | Messages delivered >= 1 times. **Zero loss of acked records, possible duplicates.** | `acks=all` + `retries > 0` (without EOS transactions on consumer) | `enable.auto.commit=false`; process and persist **before** `commitSync()`/`commitAsync()` | Moderate overhead; standard baseline |
| **Exactly-Once (EOS)** | Messages delivered and applied **exactly once**. **Zero loss, zero duplicate side effects.** | `enable.idempotence=true` + `transactional.id` + 2PC transactions | `enable.auto.commit=false`, `isolation.level=read_committed`, offsets committed via `sendOffsetsToTransaction()` | Higher latency due to coordinator RPCs & LSO gating |

### Crucial Scope Clarification on Exactly-Once

Kafka's native **Exactly-Once Semantics (EOS)** applies strictly to **Kafka-to-Kafka** topologies (`source topic -> processing -> output topic + __consumer_offsets`). When a consumer writes to an external PostgreSQL database, Stripe API, or S3 bucket, Kafka's transaction coordinator cannot participate in a two-phase commit across those external systems. For external sinks, you achieve **effectively-once** outcomes using **At-Least-Once Kafka delivery + Application-Level Idempotency** (Section 5).

---

## 3. Exactly-Once Semantics (EOS) Internals in Depth

Kafka EOS combines two layered mechanisms: **Idempotent Producers** (eliminating producer retry duplicates on single partitions) and **Kafka Transactions** (making multi-partition writes and consumer offset commits atomic).

### Component 1: Idempotent Producer (`enable.idempotence=true`)

Before idempotence (Kafka 0.11), enabling `retries > 0` risked duplicates:
1. Producer sends batch `B` to Partition Leader.
2. Leader appends `B` and replicates it to ISR.
3. Network drops before `ProduceResponse` reaches the producer.
4. Producer retries `B`; leader blindly appends `B` a second time!

Setting `enable.idempotence=true` (the **default since Kafka 3.0**) solves this cleanly:
- On startup, the producer issues an `InitProducerIdRequest` to obtain a unique 64-bit **Producer ID (PID)**.
- For each `TopicPartition`, the producer tags every outgoing `ProducerBatch` with `(PID, epoch, sequence_number)`, starting `sequence_number` at `0` and incrementing by the batch record count.
- On the broker, `ProducerStateManager` tracks the **last 5 `(baseSequence, lastSequence, offset)` batches** per PID in memory and checkpoints them into `.snapshot` files on segment roll (allowing `max.in.flight.requests.per.connection <= 5` while maintaining strict ordering!).
- When a `ProduceRequest` arrives:
  - If `incomingBaseSeq == lastAckedSeq + 1`: normal append; sequence advances.
  - If `incomingBaseSeq <= lastAckedSeq`: duplicate retry! Broker returns `ACK` with original offset **without appending**.
  - If `incomingBaseSeq > lastAckedSeq + 1`: gap detected! Broker rejects with `OutOfOrderSequenceException`.

### Component 2: Transactions, `transactional.id`, and Producer Epoch Fencing

Idempotence alone cannot prevent duplicates across **producer process restarts** (a restarted JVM receives a brand-new PID) or make writes across **multiple partitions + `__consumer_offsets` atomic**. Transactions close both gaps:

1. **`transactional.id`:** An application-assigned stable identifier (for example, `"order-enricher-shard-0"`). Configuring `transactional.id` automatically enforces `enable.idempotence=true` and `acks=all`.
2. **Producer Epoch and Zombie Fencing:** When a transactional producer starts and invokes `initTransactions()`, the **Transaction Coordinator** looks up `transactional.id` in `__transaction_state`:
   - If unknown, it allocates a fresh `PID` and `epoch = 0`.
   - If known, it keeps the same `PID`, increments **`epoch = epoch + 1`**, aborts any dangling uncommitted transaction left by the crashed instance, and persists the bumped epoch.
   - If a paused "zombie" producer from an earlier GC pause or network split wakes up and sends `ProduceRequest` or `EndTxnRequest` using the stale `epoch`, partition leaders and the coordinator immediately reject it with **`ProducerFencedException`** (`InvalidProducerEpochException`), forcing the zombie to close safely!
3. **Transaction Coordinator and `__transaction_state`:**
   - Similar to `__consumer_offsets`, `__transaction_state` is a 50-partition compacted internal topic (`transaction.state.log.replication.factor=3`, `transaction.state.log.min.isr=2` in production).
   - Coordinator broker = leader of partition `Math.abs(transactionalId.hashCode()) % transaction.state.log.num.partitions`.
   - Tracks transaction lifecycle states: `Empty`, `Ongoing`, `PrepareCommit`, `PrepareAbort`, `CompleteCommit`, `CompleteAbort`, `Dead`.

### Two-Phase Commit (2PC) Flow

```text
Application Producer              Transaction Coordinator            Output Partitions &
                                  (__transaction_state)              __consumer_offsets
--------------------              -----------------------            -------------------
1. initTransactions() ----------> Maps txnId -> (PID, epoch+1)
                                  Aborts any old open txn
2. beginTransaction()             (Local client state = IN_TRANSACTION)
3. send(outRecord) -------------> AddPartitionsToTxnRequest
                                  [Logs state: Ongoing]
   send(outRecord) ------------------------------------------------> Appends transactional batch
                                                                     (not yet visible to read_committed)
4. sendOffsetsToTransaction() --> AddOffsetsToTxnRequest
                                  [Registers __consumer_offsets]
   sendOffsetsToTransaction() -------------------------------------> Group Coordinator: TxnOffsetCommit
                                                                     (offsets written, marked uncommitted)
5. commitTransaction() ---------> EndTxnRequest(COMMIT)
                                  [PHASE 1: Logs PrepareCommit]
   commitTransaction() returns    [PHASE 2: Background async] -----> WriteTxnMarkersRequest (COMMIT)
                                  [Logs CompleteCommit]              Advances LSO -> records visible!
```

### `ConsumerGroupMetadata` vs Deprecated `String groupId`

Always invoke `producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata())` rather than the deprecated `String groupId` overload (removed in Kafka 4.0). Passing `ConsumerGroupMetadata` transmits the consumer's `member.id`, `generation_id`, and `group.instance.id` to the Group Coordinator inside `TxnOffsetCommitRequest`, fencing out stale consumer instances that lost partition ownership during a rebalance!

### Consumer Isolation Levels (`isolation.level`)

- **`read_uncommitted` (Default):** Consumers read all records up to the **High Watermark (HWM)** immediately—including uncommitted transactional batches and records belonging to transactions that later abort!
- **`read_committed`:** Consumers read only up to the **Last Stable Offset (LSO)**, defined as `min(HWM, firstOffsetOfEarliestOpenTransaction)`. The consumer client buffers transactional records until a `COMMIT` control batch arrives, and silently discards any batches tagged with an `ABORT` control marker (or listed in `FetchResponse.abortedTransactions`).

*Operational note:* Both `COMMIT` and `ABORT` markers consume 1 physical log offset in the partition. Seeing offsets increment like `100, 101, 103` (skipping `102`) in a transactional topic is completely normal—offset `102` is the transaction control record!

---

## 4. Full Transactional Read-Process-Write Pattern (EOS End-to-End)

### Critical Exception Handling Rules in an EOS Loop

1. **Fatal Fencing / Sequence Errors (`ProducerFencedException`, `OutOfOrderSequenceException`, `AuthorizationException`):** Do **not** call `abortTransaction()`—this producer instance is already fenced by a newer epoch. Close both producer and consumer immediately and exit.
2. **Retriable / Transient Transaction Errors (`KafkaException`, `TimeoutException`):** Call `producer.abortTransaction()` to clean up coordinator state, **and immediately rewind (`seek()`) the consumer back to the last committed offsets** before calling `poll()` again! Without rewinding the consumer, `consumer.position()` remains past the aborted batch and those records would be silently skipped.
3. **Partition Rebalances (`ConsumerRebalanceListener`):** Track `lastCommittedOffsets` cleanly and, if using one `transactional.id` per instance, flush/commit or abort open work cleanly on `onPartitionsRevoked()`.

### Complete Runnable Java Example: End-to-End EOS Read-Process-Write Processor

```java
package com.kafka.curriculum.reliability;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRebalanceListener;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.CooperativeStickyAssignor;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.KafkaException;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.AuthorizationException;
import org.apache.kafka.common.errors.OutOfOrderSequenceException;
import org.apache.kafka.common.errors.ProducerFencedException;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.Collection;
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;

public class ExactlyOnceReadProcessWriteProcessor {

    private static final Logger log = LoggerFactory.getLogger(ExactlyOnceReadProcessWriteProcessor.class);
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String inputTopic = args.length > 1 ? args[1] : "raw-payments";
        String outputTopic = args.length > 2 ? args[2] : "enriched-payments";
        String groupId = args.length > 3 ? args[3] : "payment-enricher-eos-group";
        String transactionalId = args.length > 4 ? args[4] : "payment-enricher-txn-worker-1";

        Properties consumerProps = new Properties();
        consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        consumerProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        consumerProps.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        // Crucial: never consume records from aborted or uncommitted upstream transactions
        consumerProps.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
        consumerProps.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
                CooperativeStickyAssignor.class.getName());

        Properties producerProps = new Properties();
        producerProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        producerProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        producerProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        // Setting transactional.id automatically enables enable.idempotence=true and acks=all
        producerProps.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, transactionalId);
        producerProps.put(ProducerConfig.TRANSACTION_TIMEOUT_CONFIG, "60000");

        KafkaConsumer<String, String> consumer = new KafkaConsumer<>(consumerProps);
        KafkaProducer<String, String> producer = new KafkaProducer<>(producerProps);

        // Tracks last safely committed offset per partition so we can rewind on abortTransaction()
        Map<TopicPartition, OffsetAndMetadata> lastCommittedOffsets = new HashMap<>();

        ConsumerRebalanceListener listener = new ConsumerRebalanceListener() {
            @Override
            public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
                for (TopicPartition tp : partitions) {
                    lastCommittedOffsets.remove(tp);
                }
            }

            @Override
            public void onPartitionsAssigned(Collection<TopicPartition> partitions) {
                Map<TopicPartition, OffsetAndMetadata> committed =
                        consumer.committed(Collections.unmodifiableSet(new java.util.HashSet<>(partitions)));
                for (TopicPartition tp : partitions) {
                    OffsetAndMetadata meta = committed.get(tp);
                    if (meta != null) {
                        lastCommittedOffsets.put(tp, meta);
                    }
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
        }, "eos-shutdown-hook"));

        try {
            // 1. Register transactional.id with Transaction Coordinator (increments epoch & fences zombies)
            producer.initTransactions();
            consumer.subscribe(Collections.singletonList(inputTopic), listener);
            log.info("EOS processor started: {} -> {} (txnId={})", inputTopic, outputTopic, transactionalId);

            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                if (records.isEmpty()) {
                    continue;
                }

                Map<TopicPartition, OffsetAndMetadata> batchOffsets = new HashMap<>();

                try {
                    // 2. Begin atomic transaction covering output writes + source offsets
                    producer.beginTransaction();

                    for (ConsumerRecord<String, String> record : records) {
                        String transformedValue = enrichPaymentPayload(record);
                        producer.send(new ProducerRecord<>(outputTopic, record.key(), transformedValue));

                        TopicPartition tp = new TopicPartition(record.topic(), record.partition());
                        batchOffsets.put(tp, new OffsetAndMetadata(record.offset() + 1));
                    }

                    // 3. Register input offsets inside the same transaction using ConsumerGroupMetadata
                    producer.sendOffsetsToTransaction(batchOffsets, consumer.groupMetadata());

                    // 4. Two-phase commit: writes COMMIT markers to outputTopic and __consumer_offsets
                    producer.commitTransaction();
                    lastCommittedOffsets.putAll(batchOffsets);
                    log.info("Committed EOS transaction for {} records across {} partitions",
                            records.count(), batchOffsets.size());

                } catch (ProducerFencedException | OutOfOrderSequenceException | AuthorizationException fatalEx) {
                    log.error("Fatal fencing/authorization error; shutting down immediately.", fatalEx);
                    running = false;
                } catch (KafkaException transientEx) {
                    log.warn("Transient transaction error; aborting and rewinding consumer offsets.", transientEx);
                    producer.abortTransaction();
                    rewindConsumerToLastCommitted(consumer, records, lastCommittedOffsets);
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
            log.info("EOS processor woken up for graceful shutdown.");
        } finally {
            producer.close(Duration.ofSeconds(10));
            consumer.close(Duration.ofSeconds(10));
        }
    }

    private static String enrichPaymentPayload(ConsumerRecord<String, String> record) {
        String raw = record.value() == null ? "{}" : record.value();
        return String.format("{\"sourcePartition\":%d,\"sourceOffset\":%d,\"payload\":%s}",
                record.partition(), record.offset(), raw.startsWith("{") ? raw : "\"" + raw + "\"");
    }

    private static void rewindConsumerToLastCommitted(
            KafkaConsumer<String, String> consumer,
            ConsumerRecords<String, String> failedBatch,
            Map<TopicPartition, OffsetAndMetadata> lastCommittedOffsets) {
        for (TopicPartition tp : failedBatch.partitions()) {
            OffsetAndMetadata committed = lastCommittedOffsets.get(tp);
            if (committed != null) {
                consumer.seek(tp, committed.offset());
            } else {
                // First batch never committed yet: rewind to earliest offset from this batch
                long firstOffsetInBatch = failedBatch.records(tp).get(0).offset();
                consumer.seek(tp, firstOffsetInBatch);
            }
        }
    }
}
```

---

## 5. Application-Level Idempotent Consumer Patterns

When consuming from Kafka into an external database (PostgreSQL, MySQL, DynamoDB, Redis) or calling external HTTP APIs, Kafka's Transaction Coordinator cannot roll back external state. Moreover, transactions add coordination latency and restrict `isolation.level=read_committed` LSO advancement. In these workloads, **At-Least-Once Kafka Delivery + Idempotent Consumer Logic** achieves effectively-once business state with simpler operational scaling.

### Three Proven Idempotency Techniques

1. **RDBMS Deduplication Table inside the Same ACID Transaction (Strongest):**
   Create a `processed_kafka_events` table with `PRIMARY KEY (topic, partition_id, offset_id)` (or `UNIQUE (event_id)` for producer-assigned UUIDs). Inside a single SQL transaction:
   ```sql
   CREATE TABLE processed_kafka_events (
       topic         VARCHAR(255) NOT NULL,
       partition_id  INT          NOT NULL,
       offset_id     BIGINT       NOT NULL,
       processed_at  TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
       PRIMARY KEY (topic, partition_id, offset_id)
   );

   CREATE TABLE account_ledger (
       order_id      VARCHAR(128) PRIMARY KEY,
       amount_cents  BIGINT       NOT NULL,
       updated_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW()
   );
   ```
   Execute `INSERT INTO processed_kafka_events ... ON CONFLICT DO NOTHING` (checking `rowsAffected == 0` -> already applied!) followed by the business `UPSERT`, then `conn.commit()`. If a crash occurs after `conn.commit()` and before `consumer.commitSync()`, Kafka replays the record, `INSERT` affects `0` rows, and the duplicate side effect is cleanly skipped!

2. **Redis `SET key value NX EX <ttl>` with State Machine:**
   For non-SQL sinks, attempt `SET idemp:<eventId> IN_PROGRESS NX EX 86400`. Caveat: if the consumer crashes *after* acquiring the Redis key but *before* calling the downstream API, a naive `SET NX` lock prevents retry until TTL expires! Mitigate this by tracking `IN_PROGRESS` (short lease TTL) vs `DONE` (long retention TTL) and verifying TTL bounds stay safely longer than your maximum consumer replay horizon.

3. **Naturally Idempotent State Transitions (Conditional Upserts):**
   Replace additive mutations (`UPDATE balances SET amount = amount + 50`) with state snapshots or monotonic version guards (`INSERT INTO orders ... ON CONFLICT (order_id) DO UPDATE SET status = EXCLUDED.status, version = EXCLUDED.version WHERE orders.version < EXCLUDED.version`).

### Complete Runnable Java Example: JDBC ACID Deduplication + Runnable Standalone Store

```java
package com.kafka.curriculum.reliability;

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

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.time.Duration;
import java.util.Collections;
import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

public class IdempotentDatabaseConsumer {

    private static final Logger log = LoggerFactory.getLogger(IdempotentDatabaseConsumer.class);
    private static volatile boolean running = true;

    public interface OrderSink {
        boolean applyIdempotently(String topic, int partition, long offset, String orderId, long amountCents);
    }

    /**
     * Production PostgreSQL / ANSI SQL JDBC sink using a single local ACID transaction
     * for both deduplication ledger insertion and domain balance upsert.
     */
    public static final class JdbcIdempotentOrderSink implements OrderSink {
        private static final String INSERT_DEDUP_SQL =
                "INSERT INTO processed_kafka_events (topic, partition_id, offset_id) " +
                "VALUES (?, ?, ?) ON CONFLICT (topic, partition_id, offset_id) DO NOTHING";

        private static final String UPSERT_ORDER_SQL =
                "INSERT INTO account_ledger (order_id, amount_cents) VALUES (?, ?) " +
                "ON CONFLICT (order_id) DO UPDATE SET amount_cents = EXCLUDED.amount_cents, updated_at = NOW()";

        private final javax.sql.DataSource dataSource;

        public JdbcIdempotentOrderSink(javax.sql.DataSource dataSource) {
            this.dataSource = dataSource;
        }

        @Override
        public boolean applyIdempotently(String topic, int partition, long offset, String orderId, long amountCents) {
            try (Connection conn = dataSource.getConnection()) {
                boolean prevAutoCommit = conn.getAutoCommit();
                conn.setAutoCommit(false);
                try (PreparedStatement dedupStmt = conn.prepareStatement(INSERT_DEDUP_SQL);
                     PreparedStatement upsertStmt = conn.prepareStatement(UPSERT_ORDER_SQL)) {

                    dedupStmt.setString(1, topic);
                    dedupStmt.setInt(2, partition);
                    dedupStmt.setLong(3, offset);
                    int inserted = dedupStmt.executeUpdate();

                    if (inserted == 0) {
                        conn.rollback();
                        return false; // Duplicate redelivery detected cleanly
                    }

                    upsertStmt.setString(1, orderId);
                    upsertStmt.setLong(2, amountCents);
                    upsertStmt.executeUpdate();

                    conn.commit();
                    return true;
                } catch (SQLException ex) {
                    conn.rollback();
                    throw ex;
                } finally {
                    conn.setAutoCommit(prevAutoCommit);
                }
            } catch (SQLException e) {
                throw new IllegalStateException("JDBC idempotent transaction failed", e);
            }
        }
    }

    /**
     * Self-contained runnable in-memory atomic sink mirroring the exact deduplication contract
     * so this class runs directly without external database setup.
     */
    public static final class InMemoryAtomicOrderSink implements OrderSink {
        private final Set<String> processedKeys = ConcurrentHashMap.newKeySet();
        private final Map<String, Long> orderLedger = new ConcurrentHashMap<>();

        @Override
        public boolean applyIdempotently(String topic, int partition, long offset, String orderId, long amountCents) {
            String dedupKey = topic + ":" + partition + ":" + offset;
            if (!processedKeys.add(dedupKey)) {
                return false;
            }
            orderLedger.put(orderId, amountCents);
            return true;
        }
    }

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String topic = args.length > 1 ? args[1] : "order-payments";
        String groupId = args.length > 2 ? args[2] : "order-ledger-idempotent-group";

        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");

        OrderSink sink = new InMemoryAtomicOrderSink();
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
        }, "idempotent-consumer-shutdown"));

        try {
            consumer.subscribe(Collections.singletonList(topic));
            while (running) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                if (records.isEmpty()) {
                    continue;
                }

                Map<TopicPartition, OffsetAndMetadata> offsetsToCommit = new HashMap<>();
                for (ConsumerRecord<String, String> record : records) {
                    String orderId = record.key() != null ? record.key() : "order-" + record.offset();
                    long amountCents = parseAmountCents(record.value());

                    boolean applied = sink.applyIdempotently(
                            record.topic(), record.partition(), record.offset(), orderId, amountCents);
                    if (applied) {
                        log.info("Applied new event partition={} offset={} orderId={} cents={}",
                                record.partition(), record.offset(), orderId, amountCents);
                    } else {
                        log.info("Skipped duplicate redelivery partition={} offset={}",
                                record.partition(), record.offset());
                    }

                    offsetsToCommit.put(
                            new TopicPartition(record.topic(), record.partition()),
                            new OffsetAndMetadata(record.offset() + 1)
                    );
                }

                // Commit after external sink commits; crash before this line safely replays & deduplicates
                consumer.commitSync(offsetsToCommit);
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
        } finally {
            consumer.close(Duration.ofSeconds(10));
        }
    }

    private static long parseAmountCents(String rawValue) {
        if (rawValue == null || rawValue.isBlank()) {
            return 0L;
        }
        try {
            return Long.parseLong(rawValue.trim());
        } catch (NumberFormatException e) {
            return Math.abs((long) rawValue.hashCode());
        }
    }
}
```

---

## 6. Replication Internals: Follower Fetch Loop, LEO, HWM, and LSO

Understanding what happens on the broker log explains why Kafka neither serves dirty reads nor loses committed records during leader election.

### Core Offset Watermarks

1. **Log End Offset (`LEO`):** The offset of the **next** message to be appended to a specific replica's physical log segment. Every leader and every follower maintains its own local `LEO`.
2. **High Watermark (`HWM`):** The minimum `LEO` across all replicas currently in the **ISR**. Records strictly below `HWM` (`offset < HWM`) are considered **committed** and visible to `read_uncommitted` consumers. Replicas never expose records at `offset >= HWM` to consumers because those records might not yet exist on every ISR member and could vanish on leader failure.
3. **Last Stable Offset (`LSO`):** The minimum of `HWM` and the `firstOffset` of any open (uncommitted) transaction on that partition (`LSO <= HWM <= LEO`). `read_committed` consumers cannot read beyond `LSO`.

### How Replication Advances HWM

```text
Partition P0 (RF=3, ISR={B1(Leader), B2, B3})

Broker B1 (Leader):   [0][1][2][3][4][5]   LEO = 6,  HWM = 4,  LSO = 3 (txn open at offset 3)
Broker B2 (Follower): [0][1][2][3][4]      LEO = 5   (sends FetchRequest fetchOffset=5)
Broker B3 (Follower): [0][1][2][3]         LEO = 4   (sends FetchRequest fetchOffset=4)

  - read_uncommitted consumers can read offsets 0..3 (offset < HWM=4).
  - read_committed consumers can read offsets 0..2 (offset < LSO=3; offset 3 is in open txn).
  - When B3 fetches offsets 4 and 5: B3 LEO becomes 6.
  - Leader updates HWM = min(B1.LEO=6, B2.LEO=5, B3.LEO=6) = 5,
    and sends HWM=5 back in the next FetchResponse to B2 and B3!
```

Followers execute a continuous **Follower Fetch Loop** almost identical to normal consumers, requesting batches starting at their local `LEO`. When the leader receives a follower's `FetchRequest(fetchOffset=k)`, it implicitly knows that follower has durably written all offsets `< k`. Once all replicas in the ISR report `LEO >= offset + 1` (or `minISR` condition under acks tracking), the leader advances `HWM` and responds to waiting `acks=all` producers.

### ISR Eviction (`replica.lag.time.max.ms`) and Leader Epochs (KIP-101)

A follower stays in the ISR as long as it catches up to the leader's `LEO` within `replica.lag.time.max.ms` (default `30000` ms). If a follower stalls or drops offline longer than `30000` ms, the leader removes it from ISR (updating ZooKeeper/KRaft metadata via `AlterPartition`) so slow followers cannot indefinitely stall `HWM` and `acks=all` producers.

Previously, relying purely on `HWM` during rapid back-to-back leader failovers caused a classic data truncation race (because followers learned `HWM` one RTT late). Kafka **KIP-101** introduced **Leader Epochs** (`.leader-epoch-checkpoint` files storing `(leaderEpoch, startOffset)` pairs). When a new leader takes over, followers execute an `OffsetsForLeaderEpoch` RPC to verify exact epoch boundaries and truncate only truly uncommitted tails—preventing silent data loss or log divergence across replicas.

---

## 7. Unclean Leader Election (`unclean.leader.election.enable`)

Suppose partition `P0` has `RF=3`, with `B1` as leader (`LEO=100, HWM=100`), `B2` in ISR (`LEO=100`), and `B3` out of ISR (`LEO=85`, stalled 10 minutes ago).

Now imagine `B1` crashes, and **before `B1` returns, `B2` also loses power**, leaving only out-of-sync `B3` alive (ISR is empty). What should the Kafka Controller do?

- **`unclean.leader.election.enable=false` (Default since Kafka 0.11 / KIP-102 — Production Standard):**
  - The controller **refuses** to elect `B3`. The partition remains offline (`LeaderNotAvailableException`) until either `B1` or `B2` recovers.
  - **Result:** Zero committed data loss; consistency preserved at the cost of temporary partition unavailability.
- **`unclean.leader.election.enable=true`:**
  - The controller elects out-of-sync `B3` (`LEO=85`) as leader immediately.
  - **Result 1 (Permanent Data Loss):** Committed records `85..99` are gone permanently.
  - **Result 2 (Log Divergence and Consumer Offset Corruption):** When `B1` and `B2` reboot, they truncate their logs back to `85` to match `B3`. Worse, existing consumers whose committed offset in `__consumer_offsets` is `100` will never read newly produced offsets `85..99` on `B3`—skipping 15 brand-new events silently!

Only enable `unclean.leader.election.enable=true` on non-critical, high-availability metrics topics where accepting new data outweighs preserving prior events. For orders, payments, CDC, or audit streams, keep `unclean.leader.election.enable=false`.

---

## 8. Message Loss Scenarios and Prevention Matrix

| Failure Vector | Root Cause | Concrete Prevention |
| :--- | :--- | :--- |
| Producer `acks=0` packet drop | Producer ignores broker errors and TCP resets | Set `acks=all` + `enable.idempotence=true` + `retries=Integer.MAX_VALUE` + `delivery.timeout.ms=120000`. |
| `acks=1` + sudden leader crash | Leader writes to OS page cache, returns `ACK`, then crashes before followers replicate | Require `acks=all`, `min.insync.replicas=2`, and `replication.factor=3`. |
| Unchecked async `producer.send()` | Calling `producer.send(rec)` without a `Callback` silently drops `RecordTooLargeException` or `TimeoutException` | Always pass a `Callback` checking `exception != null`; route failed records to fallback storage/alerts. |
| Single replica (`RF=1`) power failure | Broker writes to OS page cache asynchronously (`flush.messages` defaults to effectively OS schedule) | Never run `replication.factor=1` in production; cross-broker replication provides durability in memory and disk. |
| `unclean.leader.election.enable=true` | Out-of-sync follower elected leader while ISR is offline | Keep `unclean.leader.election.enable=false` at broker and topic levels. |
| Consumer auto-commit with async handoff | `poll()` commits offsets while records remain queued in worker memory; crash drops in-memory queue | Set `enable.auto.commit=false`; commit offsets only after processing + downstream write commit. |
| Log/offset retention expiration | Consumer lags behind `retention.ms` (segments deleted), or idle group exceeds `offsets.retention.minutes` + `auto.offset.reset=latest` | Monitor lag continuously, size `retention.ms` >= 7 days, increase `offsets.retention.minutes`, use `auto.offset.reset=earliest` or `none`. |

---

## 9. Consumer Lag Monitoring and Observability

### Defining Lag

For a partition `P`, **Consumer Lag** measures how far behind the tail of the partition a consumer group sits:

```text
Partition Lag = Log End Offset (LEO) - Group Committed Offset
```

*(For `read_committed` transactional consumers, effective consumable lag is `LSO - Group Committed Offset`, though CLI tools typically compute `LEO - CURRENT-OFFSET`, which includes control markers and open transactional records.)*

### CLI Inspection with `kafka-consumer-groups`

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group payment-enricher-eos-group
```

Typical output:

```text
GROUP                      TOPIC         PARTITION CURRENT-OFFSET LOG-END-OFFSET LAG   CONSUMER-ID               HOST          CLIENT-ID
payment-enricher-eos-group raw-payments  0         14820          14825          5     consumer-1-9f3a...        /10.0.4.12    consumer-1
payment-enricher-eos-group raw-payments  1         15010          15010          0     consumer-1-9f3a...        /10.0.4.12    consumer-1
payment-enricher-eos-group raw-payments  2         14100          19850          5750  consumer-2-881c...        /10.0.4.19    consumer-2
```

Notice Partition 2 has `LAG = 5750`—a hot key or degraded pod (`consumer-2`) is falling behind while Partition 1 stays caught up. Also inspect group health via `--describe --state` (`Stable` vs stuck in `PreparingRebalance`) and `--members --verbose`.

### Production Monitoring Stack and When `lag == 0` Is Misleading

1. **Client JMX Metrics:** Every `KafkaConsumer` exports `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*` including `records-lag-max`, `records-lag`, and `records-consumed-rate`.
2. **Prometheus Kafka Exporter (`kafka_exporter`):** Exposes `kafka_consumergroup_lag` and `kafka_topic_partition_current_offset` without instrumenting every client JVM.
3. **LinkedIn Burrow:** Evaluates lag **trend over sliding windows** rather than brittle static thresholds (`OK`, `WARN`, `ERR`, `STALL`), distinguishing normal traffic bursts (lag rising temporarily then draining) from stuck consumers (offset stationary while `LEO` climbs).

**Why `lag == 0` Is NOT Always Healthy:**
- **Upstream Producer Outage:** If producers stopped writing, `LEO` freezes and `lag == 0` even while your pipeline is dead.
- **Silent Exception Swallowing:** A buggy consumer catching exceptions and still calling `commitSync()` advances `CURRENT-OFFSET == LEO` (`lag == 0`) while dropping every message!
- **Time-Based Lag vs. Offset Count:** `10,000` lag on a `100,000 msg/sec` topic equals 100ms delay (healthy), whereas `10,000` lag on a `1 msg/sec` topic equals nearly 3 hours of SLA breach! Alert on **estimated time lag (`lag / consume_rate`)**, **lag slope**, and **consumer group state != `Stable`**.

### Complete Runnable Java Example: Programmatic Lag Inspector via `AdminClient`

```java
package com.kafka.curriculum.reliability;

import org.apache.kafka.clients.admin.AdminClient;
import org.apache.kafka.clients.admin.AdminClientConfig;
import org.apache.kafka.clients.admin.ListOffsetsResult;
import org.apache.kafka.clients.admin.OffsetSpec;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.common.TopicPartition;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.HashMap;
import java.util.Map;
import java.util.Properties;
import java.util.concurrent.ExecutionException;

public class ConsumerLagMonitor {

    private static final Logger log = LoggerFactory.getLogger(ConsumerLagMonitor.class);

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String groupId = args.length > 1 ? args[1] : "payment-enricher-eos-group";

        Properties adminProps = new Properties();
        adminProps.put(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        adminProps.put(AdminClientConfig.REQUEST_TIMEOUT_MS_CONFIG, "10000");

        try (AdminClient admin = AdminClient.create(adminProps)) {
            Map<TopicPartition, OffsetAndMetadata> groupOffsets =
                    admin.listConsumerGroupOffsets(groupId).partitionsToOffsetAndMetadata().get();

            if (groupOffsets.isEmpty()) {
                log.warn("Consumer group '{}' has no committed offsets.", groupId);
                return;
            }

            Map<TopicPartition, OffsetSpec> latestRequests = new HashMap<>();
            for (TopicPartition tp : groupOffsets.keySet()) {
                latestRequests.put(tp, OffsetSpec.latest());
            }

            Map<TopicPartition, ListOffsetsResult.ListOffsetsResultInfo> endOffsets =
                    admin.listOffsets(latestRequests).all().get();

            long totalLag = 0L;
            System.out.printf("%-28s %-10s %-16s %-16s %-10s%n",
                    "TOPIC", "PARTITION", "COMMITTED", "LOG-END-OFFSET", "LAG");

            for (Map.Entry<TopicPartition, OffsetAndMetadata> entry : groupOffsets.entrySet()) {
                TopicPartition tp = entry.getKey();
                long committed = entry.getValue() != null ? entry.getValue().offset() : 0L;
                long leo = endOffsets.containsKey(tp) ? endOffsets.get(tp).offset() : 0L;
                long lag = Math.max(0L, leo - committed);
                totalLag += lag;

                System.out.printf("%-28s %-10d %-16d %-16d %-10d%n",
                        tp.topic(), tp.partition(), committed, leo, lag);
            }

            System.out.printf("Total lag for group '%s': %d messages%n", groupId, totalLag);
        }
    }
}
```

---

## 10. Poison Pill Handling and Resilient Recovery

A **Poison Pill** is any record that deterministically triggers an unhandled exception every time a consumer tries to read or process it. Left unhandled, the consumer crashes, restarts (or triggers a rebalance), re-reads the exact same uncommitted offset, and loops indefinitely—halting consumption across the entire partition.

### The Deserialization Trap Inside `poll()`

A common mistake is writing `try { process(record); } catch (Exception e) { sendToDlq(record); }` while leaving `StringDeserializer` or `JsonDeserializer` configured on the consumer. Because `KafkaConsumer` deserializes keys and values **inside `consumer.poll()`** before constructing `ConsumerRecords`, a single malformed payload throws `RecordDeserializationException` directly from `poll()`—preventing *any* healthy records in that batch from being returned and leaving the fetch cursor stuck on the bad offset!

### Three Strategies to Defeat Poison Pills

1. **Catch `RecordDeserializationException` Around `poll()`:** Extract `ex.topicPartition()` and `ex.offset()`, emit an alert/audit record, advance past the corrupted record via `consumer.seek(ex.topicPartition(), ex.offset() + 1)` + `commitSync()`, and continue polling!
2. **Use `ByteArrayDeserializer` + Application-Level Parsing:** Fetch raw `byte[]` safely inside `poll()`, deserialize per record inside a `try/catch` block, and route invalid bytes directly to `<topic>-dlq` with original raw key/value bytes and diagnostic headers intact.
3. **Bounded Exponential Backoff + `ErrorHandler`:** For transient failures, retry with jittered exponential backoff capped safely inside `max.poll.interval.ms` (or offload to non-blocking retry topics), then send exhausted records to DLQ. In Spring Kafka, pair `ErrorHandlingDeserializer` (wrapping the real delegate deserializer) with `DefaultErrorHandler` and `DeadLetterPublishingRecoverer`.

### Complete Runnable Java Example: Poison-Pill-Resilient Consumer with `RecordDeserializationException` Recovery + Bounded Backoff + DLQ

```java
package com.kafka.curriculum.reliability;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.clients.consumer.OffsetAndMetadata;
import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.common.TopicPartition;
import org.apache.kafka.common.errors.RecordDeserializationException;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.ByteArraySerializer;
import org.apache.kafka.common.serialization.IntegerDeserializer;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.time.Instant;
import java.util.Collections;
import java.util.Map;
import java.util.Properties;

public class PoisonPillResilientConsumer {

    private static final Logger log = LoggerFactory.getLogger(PoisonPillResilientConsumer.class);
    private static final int MAX_TRANSIENT_ATTEMPTS = 3;
    private static final long INITIAL_BACKOFF_MS = 100L;
    private static volatile boolean running = true;

    public static void main(String[] args) {
        String bootstrapServers = args.length > 0 ? args[0] : "localhost:9092";
        String sourceTopic = args.length > 1 ? args[1] : "sensor-readings";
        String dlqTopic = sourceTopic + "-dlq";
        String groupId = args.length > 2 ? args[2] : "sensor-resilient-group";

        Properties consumerProps = new Properties();
        consumerProps.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        consumerProps.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        // Typed deserializers can throw RecordDeserializationException on malformed bytes
        consumerProps.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, IntegerDeserializer.class.getName());
        consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
        consumerProps.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        consumerProps.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, "50");

        Properties dlqProps = new Properties();
        dlqProps.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        dlqProps.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, ByteArraySerializer.class.getName());
        dlqProps.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, ByteArraySerializer.class.getName());
        dlqProps.put(ProducerConfig.ACKS_CONFIG, "all");
        dlqProps.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, "true");

        KafkaConsumer<String, Integer> consumer = new KafkaConsumer<>(consumerProps);
        KafkaProducer<byte[], byte[]> dlqProducer = new KafkaProducer<>(dlqProps);

        final Thread mainThread = Thread.currentThread();
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            consumer.wakeup();
            try {
                mainThread.join(10_000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "poison-pill-shutdown"));

        try {
            consumer.subscribe(Collections.singletonList(sourceTopic));

            while (running) {
                ConsumerRecords<String, Integer> records;
                try {
                    records = consumer.poll(Duration.ofMillis(500));
                } catch (RecordDeserializationException deserEx) {
                    handleDeserializationPoisonPill(consumer, dlqProducer, dlqTopic, deserEx);
                    continue;
                }

                for (ConsumerRecord<String, Integer> record : records) {
                    processWithBoundedExponentialBackoff(record, dlqProducer, dlqTopic);

                    Map<TopicPartition, OffsetAndMetadata> committed = Collections.singletonMap(
                            new TopicPartition(record.topic(), record.partition()),
                            new OffsetAndMetadata(record.offset() + 1)
                    );
                    consumer.commitSync(committed);
                }
            }
        } catch (WakeupException e) {
            if (running) {
                throw e;
            }
        } finally {
            dlqProducer.flush();
            dlqProducer.close(Duration.ofSeconds(10));
            consumer.close(Duration.ofSeconds(10));
        }
    }

    private static void handleDeserializationPoisonPill(
            KafkaConsumer<String, Integer> consumer,
            KafkaProducer<byte[], byte[]> dlqProducer,
            String dlqTopic,
            RecordDeserializationException ex) {
        TopicPartition tp = ex.topicPartition();
        long badOffset = ex.offset();
        log.error("Deserialization poison pill at {} offset {}: {}. Skipping and recording metadata to DLQ.",
                tp, badOffset, ex.getMessage());

        byte[] diagnosticPayload = String.format(
                "{\"error\":\"RecordDeserializationException\",\"partition\":%d,\"offset\":%d,\"cause\":\"%s\"}",
                tp.partition(), badOffset, sanitize(ex.getMessage())
        ).getBytes(StandardCharsets.UTF_8);

        ProducerRecord<byte[], byte[]> dlqRecord =
                new ProducerRecord<>(dlqTopic, tp.toString().getBytes(StandardCharsets.UTF_8), diagnosticPayload);
        dlqRecord.headers().add("x-dlq-original-topic", tp.topic().getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-original-partition",
                Integer.toString(tp.partition()).getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-original-offset",
                Long.toString(badOffset).getBytes(StandardCharsets.UTF_8));

        try {
            dlqProducer.send(dlqRecord).get();
            consumer.seek(tp, badOffset + 1);
            consumer.commitSync(Collections.singletonMap(tp, new OffsetAndMetadata(badOffset + 1)));
        } catch (Exception dlqEx) {
            throw new IllegalStateException("Failed to record poison pill metadata to DLQ", dlqEx);
        }
    }

    private static void processWithBoundedExponentialBackoff(
            ConsumerRecord<String, Integer> record,
            KafkaProducer<byte[], byte[]> dlqProducer,
            String dlqTopic) {
        Exception lastEx = null;
        for (int attempt = 1; attempt <= MAX_TRANSIENT_ATTEMPTS; attempt++) {
            try {
                validateReading(record);
                return;
            } catch (IllegalArgumentException validationEx) {
                // Non-retriable domain validation error: route straight to DLQ
                sendBusinessFailureToDlq(record, dlqProducer, dlqTopic, validationEx);
                return;
            } catch (Exception transientEx) {
                lastEx = transientEx;
                long delayMs = INITIAL_BACKOFF_MS * (1L << (attempt - 1));
                log.warn("Transient failure on offset {} (attempt {}/{}), backing off {} ms",
                        record.offset(), attempt, MAX_TRANSIENT_ATTEMPTS, delayMs);
                sleepQuietly(delayMs);
            }
        }
        sendBusinessFailureToDlq(record, dlqProducer, dlqTopic, lastEx);
    }

    private static void validateReading(ConsumerRecord<String, Integer> record) {
        if (record.value() == null || record.value() < -100 || record.value() > 500) {
            throw new IllegalArgumentException("Sensor reading out of physical bounds: " + record.value());
        }
        log.info("Accepted reading key={} partition={} offset={} value={}",
                record.key(), record.partition(), record.offset(), record.value());
    }

    private static void sendBusinessFailureToDlq(
            ConsumerRecord<String, Integer> record,
            KafkaProducer<byte[], byte[]> dlqProducer,
            String dlqTopic,
            Exception cause) {
        byte[] keyBytes = record.key() != null ? record.key().getBytes(StandardCharsets.UTF_8) : null;
        byte[] valBytes = record.value() != null
                ? Integer.toString(record.value()).getBytes(StandardCharsets.UTF_8)
                : new byte[0];

        ProducerRecord<byte[], byte[]> dlqRecord = new ProducerRecord<>(dlqTopic, keyBytes, valBytes);
        dlqRecord.headers().add("x-dlq-original-topic", record.topic().getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-original-offset",
                Long.toString(record.offset()).getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-exception-message",
                sanitize(cause.getMessage()).getBytes(StandardCharsets.UTF_8));
        dlqRecord.headers().add("x-dlq-failed-at", Instant.now().toString().getBytes(StandardCharsets.UTF_8));

        try {
            dlqProducer.send(dlqRecord).get();
        } catch (Exception e) {
            throw new IllegalStateException("Unable to forward failed record to DLQ", e);
        }
    }

    private static String sanitize(String input) {
        return input == null ? "unknown" : input.replace("\"", "'");
    }

    private static void sleepQuietly(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

---

## 11. Production Reliability Checklist

1. **Topic & Broker Defaults:** Enforce `replication.factor=3`, `min.insync.replicas=2`, `unclean.leader.election.enable=false`, `offsets.topic.replication.factor=3`, `transaction.state.log.replication.factor=3`, `transaction.state.log.min.isr=2`.
2. **Producer Hardening:** Set `acks=all`, `enable.idempotence=true`, `retries=Integer.MAX_VALUE`, `delivery.timeout.ms=120000`, `max.in.flight.requests.per.connection=5`, and never ignore async `Callback` exceptions.
3. **Consumer Hardening:** Set `enable.auto.commit=false`, `CooperativeStickyAssignor`, `isolation.level=read_committed` (when reading transactional topics), and commit offsets strictly after processing/external persistence.
4. **External State vs. Kafka-to-Kafka:** Use `sendOffsetsToTransaction(offsets, consumer.groupMetadata())` for Kafka-to-Kafka EOS; use local ACID RDBMS deduplication tables (`PRIMARY KEY (topic, partition_id, offset_id)`) or idempotent upserts for database sinks.
5. **Operational Readiness:** Monitor lag velocity (Burrow / Prometheus), consumer group state (`Stable`), under-replicated partitions (`UnderReplicatedPartitions == 0`), offline partitions (`OfflinePartitionsCount == 0`), and DLQ growth alerts.
