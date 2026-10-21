# Module 2: Apache Kafka Producers

Writing to Kafka reliably at scale requires understanding what happens inside the `KafkaProducer` client between your application calling `send()` and a partition leader replicating bytes across its In-Sync Replicas. Misconfigured batching wastes network bandwidth, misconfigured `acks` and `min.insync.replicas` silently lose data during broker restarts, and unmonitored buffer pools cause sudden application latency spikes.

This module covers the internal pipeline of the Kafka producer, durability and ordering guarantees, batching and compression mechanics, custom serialization and partitioning, interceptors, production observability, and complete runnable implementations in both Java and Python.

---

## Table of Contents

1. [Producer Internal Pipeline](#1-producer-internal-pipeline)
2. [RecordAccumulator and Batching Mechanics](#2-recordaccumulator-and-batching-mechanics)
3. [Partitioning and Routing Strategies](#3-partitioning-and-routing-strategies)
4. [Acknowledgement Modes (`acks`) and Durability Math](#4-acknowledgement-modes-acks-and-durability-math)
5. [Idempotent Producer Internals](#5-idempotent-producer-internals)
6. [Retries, Ordering, and Delivery Timeouts](#6-retries-ordering-and-delivery-timeouts)
7. [Compression Mechanics](#7-compression-mechanics)
8. [Custom Serializers and Schema Registry Workflow](#8-custom-serializers-and-schema-registry-workflow)
9. [ProducerInterceptor](#9-producerinterceptor)
10. [Complete Runnable Java Producer](#10-complete-runnable-java-producer)
11. [Complete Runnable Python Producer](#11-complete-runnable-python-producer)
12. [Producer Metrics and Observability](#12-producer-metrics-and-observability)

---

## 1. Producer Internal Pipeline

When your application calls `producer.send(record)`, the record does **not** trigger a synchronous TCP write to a broker. Instead, `KafkaProducer` decouples application threads from network I/O using a two-thread architecture:

1. **Application Thread(s)**: Execute interceptors, metadata checks, serialization, partitioning, and append into an in-memory batch buffer (`RecordAccumulator`), returning a `Future<RecordMetadata>` immediately.
2. **Sender Thread (Single Background I/O Thread)**: Drains ready batches from the `RecordAccumulator`, groups them by destination leader broker, sends `ProduceRequest` frames asynchronously via `NetworkClient` (Java NIO `Selector`), handles retries, and executes user `Callback` handlers upon broker acknowledgement.

```text
Application Thread
  |
  v
KafkaProducer.send(record, callback)
  |--> [1] ProducerInterceptor.onSend()       (inspect/enrich headers before serialization)
  |--> [2] Metadata Lookup (waitOnMetadata)   (blocks up to max.block.ms if topic unknown)
  |--> [3] Key & Value Serializer             (object -> byte[])
  |--> [4] Partitioner                        (murmur2(key) % N, sticky, or custom)
  |--> [5] RecordAccumulator.append()         (copy bytes into Partition Deque<ProducerBatch>)
  |        (blocks up to max.block.ms if BufferPool exhausted)
  |--> Returns Future<RecordMetadata> to caller immediately

---------------------------------------------------------------------------------------
Background Sender Thread (Single I/O Thread per KafkaProducer instance)
  |
  |--> [6] Polls RecordAccumulator for ready batches (batch full OR linger.ms elapsed)
  |--> [7] Groups batches by Leader Broker Node ID
  |--> [8] Compresses batch (lz4/zstd/snappy/gzip) & assigns PID + sequence number
  |--> [9] NetworkClient sends ProduceRequest over TCP via NIO Selector
  |--> [10] Receives ProduceResponse -> resolves Future & runs Callback.onCompletion()
  |                                  -> runs ProducerInterceptor.onAcknowledgement()
```

### Key Threading Rules for Production Code

- **`KafkaProducer` is thread-safe**: Instantiate **one shared `KafkaProducer` instance** per JVM process (or per security context) and share it across worker threads. Creating a new producer per request defeats batching and exhausts sockets.
- **Never block inside a `Callback`**: Because callbacks run directly on the single background `Sender` thread, executing a blocking DB write, HTTP call, or `Thread.sleep()` inside `onCompletion()` stalls network I/O for every partition handled by that producer. Offload slow error handling to a separate executor pool.

---

## 2. RecordAccumulator and Batching Mechanics

The `RecordAccumulator` is the staging area between application threads and the network. Internally, it maintains a `ConcurrentMap<TopicPartition, Deque<ProducerBatch>>` alongside a fixed-size `BufferPool`.

### Memory Allocation (`buffer.memory`, `batch.size`, `max.block.ms`)

- **`buffer.memory`** (default: `33554432` bytes = 32 MB): Total heap memory ceiling reserved for the producer's outgoing batches (including compressed/uncompressed batches awaiting send and in-flight buffers).
- **`batch.size`** (default: `16384` bytes = 16 KB): Upper byte limit for a single `ProducerBatch`. The `BufferPool` pre-allocates a pool of reusable `ByteBuffer` chunks sized to `batch.size`, avoiding constant garbage collection churn under heavy throughput.
- **Oversized Record Caveat**: If a single serialized record exceeds `batch.size`, it cannot fit in a pooled `16 KB` buffer. `BufferPool` temporarily allocates an unpooled buffer matching the record's size, bypasses batch pooling, and sends it alone—creating extra GC overhead. Always tune `batch.size` above your p95 record size (common production value: `65536` = 64 KB or `131072` = 128 KB).
- **`max.block.ms`** (default: `60000` ms = 60 s): If application threads call `send()` faster than the `Sender` thread drains batches to brokers, `buffer.memory` fills up. Subsequent `send()` calls block for up to `max.block.ms` waiting for memory to free up (or waiting for initial topic metadata) before throwing `org.apache.kafka.common.errors.TimeoutException`.

### When Is a Batch Sent? (`batch.size` vs. `linger.ms`)

A `ProducerBatch` sitting in a `TopicPartition`'s deque becomes eligible for the `Sender` thread as soon as **any** of these conditions holds:

1. **Batch Full**: The batch reaches `batch.size` bytes (or cannot fit the next incoming record).
2. **Linger Expired**: The batch has waited in the accumulator for `linger.ms` milliseconds (default `0` ms).
3. **Piggybacking on Ready Broker**: Another partition hosted on the **same leader broker** has a ready batch—so the `Sender` drains all waiting batches for that broker in one network request.
4. **Explicit Flush or Close**: Application calls `producer.flush()` or `producer.close()`.

```text
linger.ms = 0 (Default):
  Sender wakes up immediately -> sends 1-record batches under light load (low latency, poor compression).

linger.ms = 10, batch.size = 65536:
  Sender waits up to 10ms -> accumulates dozens/hundreds of records ->
  better Zstd/LZ4 compression ratio, fewer ProduceRequests, higher broker throughput (+0..10ms latency).
```

---

## 3. Partitioning and Routing Strategies

If the application specifies an explicit integer partition in `new ProducerRecord<>(topic, partition, key, value)`, the producer skips the partitioner entirely (after validating the partition exists). Otherwise, Kafka routes records using either the built-in partitioner or a custom `Partitioner`.

### Built-in Partitioning Rules

1. **Non-null Key (`murmur2` hashing)**:
   Kafka computes:
   ```java
   int partition = Utils.toPositive(Utils.murmur2(serializedKeyBytes)) % numPartitions;
   ```
   Murmur2 is fast, deterministic across runs, and produces uniform distribution without cryptographic overhead. All records sharing the same serialized key bytes always map to the same partition—guaranteeing chronological ordering per entity (e.g., all events for `orderId=9812` stay ordered).

2. **Null Key (Sticky Partitioning, KIP-480)**:
   Old Kafka clients cycled null-key records round-robin across partitions (`P0 -> P1 -> P2`), scattering 3 messages across 3 tiny uncompressible batches. Modern Kafka uses **Sticky Partitioning**: null-key records stick to a single randomly chosen partition until its current batch fills (`batch.size`) or drains (`linger.ms`), at which point the producer switches to another partition. In Kafka 3.3+, `BuiltInPartitioner` also adapts sticky selection away from brokers with growing queue backpressure (`partitioner.adaptive.partitioning.enable=true`).

### Custom Partitioner Use Cases

Implement `org.apache.kafka.clients.producer.Partitioner` when business semantics demand non-uniform routing:
- **Tenant Isolation / Noisy Neighbor Protection**: Route high-volume enterprise tenants (`vip-*`) to dedicated partitions (`0..1`) while hashing standard tenants across the remaining partitions (`2..N-1`) so a burst from one VIP cannot delay standard customers.
- **Geographic Sharding**: Route events by region prefix (`EU-`, `US-`, `APAC-`) to partitions pinned to specific rack-local followers.

> **Ordering Warning**: Custom partitioners must remain **100% deterministic** across all producer instances, and changing a topic's partition count changes `% numPartitions`—breaking key affinity between historical and new records.

---

## 4. Acknowledgement Modes (`acks`) and Durability Math

The `acks` setting controls when the partition leader considers a `ProduceRequest` committed and sends a `ProduceResponse` back to the producer.

| Setting | Broker Wait Condition | Throughput / Latency | Failure Scenario & Data Loss |
|---|---|---|---|
| **`acks=0`** | Producer does not wait for any broker response. | Highest throughput, lowest latency. | **High loss risk.** Socket drops, broker crashes, or `RecordTooLarge` errors go completely unnoticed; `RecordMetadata.offset()` is `-1`; retries never occur. |
| **`acks=1`** | Leader writes batch to its local OS page cache and responds immediately before followers replicate. | Medium-high throughput, low latency. | **Leader-crash loss.** If leader crashes immediately after ACK and before followers fetch that offset, a newly elected leader lacks the record—silently losing committed data. |
| **`acks=all`** (`-1`) | Leader writes locally **and** waits until **every replica currently in the ISR** replicates the batch (advancing High Watermark). | Slightly higher latency (1 RTT to slowest ISR), maximum durability. | **Zero committed loss** when combined with `min.insync.replicas >= 2` and `unclean.leader.election.enable=false`. |

### The `acks=1` Data Loss Scenario

```text
t0: Producer (acks=1) sends offset 500 ---> Leader (Broker 1) appends offset 500 to page cache.
t1: Leader (Broker 1) immediately sends ACK to Producer! Producer believes offset 500 is safe.
t2: Broker 1 suffers a power failure BEFORE Followers (Broker 2, Broker 3) pull offset 500.
t3: Controller elects Broker 2 (LEO = 499) as new leader.
t4: Offset 500 is PERMANENTLY LOST. When Broker 1 later restarts as a follower, it truncates its log to 499!
```

### Safe Production Durability Math

Always pair producer `acks=all` with topic/broker `min.insync.replicas=2` and `replication.factor=3`:

```text
Guarantee Condition:
  acks=all + replication.factor=3 + min.insync.replicas=2 + unclean.leader.election.enable=false

- 0 brokers down (ISR=3): Writes succeed (replicated to 3 nodes).
- 1 broker down  (ISR=2): Writes succeed (2 >= min.insync.replicas=2; survives another node crash if clean).
- 2 brokers down (ISR=1): Writes rejected with NotEnoughReplicasException (1 < 2).
                          Consistency preserved: zero false ACKs!
```

Since Kafka 3.0, `acks=all` is the default value for `KafkaProducer`.

---

## 5. Idempotent Producer Internals

Even with `acks=all`, retries alone can cause **duplicate records** (**at-least-once** delivery):

```text
t0: Producer sends Batch [seq=0].
t1: Leader writes Batch [seq=0], replicates to ISR, advances HW.
t2: Network ACK drops before reaching Producer -> Producer sees RequestTimedOutException.
t3: Producer retries Batch [seq=0].
t4: Without idempotence, Leader appends the EXACT SAME Batch a second time at offset + 1!
```

### How `enable.idempotence=true` Eliminates Retry Duplicates

Introduced in KIP-98 (and enabled by default since Kafka 3.0), the idempotent producer adds lightweight broker-side sequence tracking:

1. **Producer ID (`PID`) Assignment**: On initialization, the producer issues an `InitProducerId` RPC to any broker and receives a unique 64-bit `PID` and `epoch=0`.
2. **Per-Partition Monotonic Sequence Numbers**: The producer maintains an independent `int32` sequence counter per `TopicPartition` starting at `0` (`seq=0, 1, 2...`), stamped in the `RecordBatch` header alongside `PID`.
3. **Broker Sequence Window (Last 5 Batches)**: Each partition leader caches a sliding window of the **most recent 5 `(PID, seq)` entries** in memory (persisted across clean broker shutdowns via `.snapshot` files).
   - If `batch.baseSequence == lastCommittedSeq + 1`: Append normally and update `lastCommittedSeq`.
   - If `batch.lastSequence <= lastCommittedSeq`: **Duplicate detected!** Broker ignores the append (does not write to `.log`) and returns a normal success `ProduceResponse` to the producer.
   - If `batch.baseSequence > lastCommittedSeq + 1`: **Gap detected!** Broker returns `OutOfOrderSequenceException` so earlier failed batches retry first, preserving strict ordering.

### Guarantees, Limitations, and Enforced Settings

- **Guarantee**: **Exactly-once delivery per partition, per producer session** (zero duplicates caused by producer retries or broker failovers, with strict ordering even with pipelining).
- **Session boundary limitation**: Because an unconfigured `KafkaProducer` receives a **brand-new PID** upon process restart, idempotence alone does **not** deduplicate records if your application crashes and replays the same input after restarting. Cross-restart atomic guarantees require Kafka Transactions (`transactional.id`) or downstream consumer idempotency keys.
- **Automatic configuration constraints**: Setting `enable.idempotence=true` automatically defaults/enforces:
  - `acks=all` (setting `acks=0` or `acks=1` throws `ConfigException`)
  - `retries > 0` (defaults to `Integer.MAX_VALUE`)
  - `max.in.flight.requests.per.connection <= 5` (setting `> 5` throws `ConfigException` because the broker tracks a 5-batch sequence window per PID)

---

## 6. Retries, Ordering, and Delivery Timeouts

Network blips and leader failovers happen routinely in distributed clusters. Understanding how Kafka handles transient errors prevents both premature failures and silent out-of-order writes.

### Retriable vs. Non-Retriable Errors

- **Retriable Exceptions** (handled automatically by `Sender` thread):
  - `NotLeaderOrFollowerException` (leadership moved during rolling broker restart)
  - `LeaderNotAvailableException` (election in progress)
  - `NetworkException` / `DisconnectException`
  - `RequestTimedOutException`
  - `NotEnoughReplicasException` / `NotEnoughReplicasAfterAppendException`
- **Non-Retriable Exceptions** (failed immediately; delivered to `Callback` / `Future`):
  - `RecordTooLargeException` (batch exceeds broker `max.message.bytes` or producer `max.request.size`)
  - `SerializationException`
  - `TopicAuthorizationException` / `ClusterAuthorizationException`
  - `InvalidTopicException`

### How `delivery.timeout.ms`, `request.timeout.ms`, `retries`, and `retry.backoff.ms` Interact

Modern Kafka replaces retry-count guesswork with a **time-budget model** centered on `delivery.timeout.ms`:

```text
send() called ----|----------- linger.ms -----------|
                  |--- request.timeout.ms ---| retry.backoff.ms |--- request.timeout.ms ---|
                  |<-------------------------- delivery.timeout.ms (default 120,000 ms) ----------------->|
```

- **`retries`** (default: `2147483647` / `Integer.MAX_VALUE`): Leave at default! Bounding retries artificially (e.g., `retries=3`) can fail a batch during a 4-second leader election. Let `delivery.timeout.ms` govern failure deadline instead.
- **`request.timeout.ms`** (default: `30000` ms): Maximum time the client waits for a response to a single `ProduceRequest` over TCP.
- **`retry.backoff.ms`** (default: `100` ms, with exponential backoff up to `retry.backoff.max.ms=1000` ms in Kafka 3.7+): Wait period before retrying a failed request, allowing metadata refreshes to discover the new partition leader.
- **`delivery.timeout.ms`** (default: `120000` ms = 2 minutes): Hard upper bound from `RecordAccumulator.append()` until success or permanent failure. Kafka enforces `delivery.timeout.ms >= linger.ms + request.timeout.ms`.

### `max.in.flight.requests.per.connection` and Ordering

`max.in.flight.requests.per.connection` (default `5`) limits how many unacknowledged `ProduceRequest` batches a producer may pipeline over a single broker TCP connection concurrently.

- **Without idempotence (`enable.idempotence=false`) and `max.in.flight > 1`**:
  If `Batch 1` fails with a transient error while `Batch 2` (pipelined right behind it) succeeds, retrying `Batch 1` writes `Batch 1` *after* `Batch 2`—**reordering records**! Historically, teams had to set `max.in.flight.requests.per.connection=1`, hurting throughput.
- **With idempotence (`enable.idempotence=true`) and `max.in.flight <= 5`**:
  If `Batch 1 (seq=0)` fails and `Batch 2 (seq=1)` reaches the broker first, the broker rejects `Batch 2` with `OutOfOrderSequenceException`. The producer retries both in sequence order (`seq=0`, then `seq=1`), preserving **both** 5x pipelining throughput and strict per-partition order.

---

## 7. Compression Mechanics

Kafka applies compression at the **`RecordBatch` level**—never one record at a time—because compression algorithms exploit repeated field names, JSON keys, and enum strings across batches of similar records.

### End-to-End Compression Flow

```text
Producer (batches 100 records) --[compresses batch]--> Wire Transfer (compressed)
  --> Broker stores compressed batch directly in .log (zero decompression!)
  --> Consumer fetches compressed batch --[decompresses batch]--> Application
```

**Important Broker Rule**: Keep topic configuration `compression.type=producer` (the default). If a topic overrides `compression.type=gzip` while producers send `lz4`, the broker must waste CPU decompressing every incoming batch and recompressing it before writing to disk.

### Compression Codec Comparison

| Codec | Compression Ratio | CPU Overhead | Throughput / Speed | When to Choose |
|---|---|---|---|---|
| **`none`** | 1.0x (none) | Lowest | Highest raw CPU efficiency | Already compressed binary payloads (JPEG, encrypted blobs, Parquet) where CPU yields 0% savings. |
| **`lz4`** | Good (~2x–3x on JSON) | Very low | Extremely fast compress & decompress | **Best default for low-latency, high-throughput services** where CPU is precious. |
| **`snappy`** | Moderate (~2x on JSON) | Low | Fast | Legacy Google/Hadoop compatibility; generally superseded by `lz4` or `zstd`. |
| **`zstd`** | **Best** (~3x–5x on JSON) | Moderate | Fast decompress, moderate compress | **Best default for production telemetry, CDC, and high-volume JSON/Avro** where network bandwidth and broker disk storage cost dominate. |
| **`gzip`** | High (~3x–4x) | **Highest** | Slowest | Rarely recommended; high CPU cost creates producer/consumer bottlenecks. |

---

## 8. Custom Serializers and Schema Registry Workflow

Kafka brokers treat keys and values purely as opaque `byte[]` arrays. Applications serialize typed domain objects into bytes on the producer and deserialize them on the consumer.

### Serialization Formats

1. **Plain Strings / JSON (Jackson)**: Human-readable, easy to debug with `kafka-console-consumer`, zero extra infrastructure—**but** verbose payload size and lacks compile-time or broker-enforced schema evolution guards (renaming a field silently breaks downstream parsers).
2. **Apache Avro / Protobuf with Schema Registry**: Compact binary encoding (field names omitted from every record!), strong typing, and centralized schema evolution validation (`BACKWARD`, `FORWARD`, `FULL` compatibility modes).

### How Schema Registry Works at Runtime

```text
1. Producer creates OrderEvent (Avro SpecificRecord or GenericRecord).
2. KafkaAvroSerializer checks local cache; if unseen, sends HTTP POST to Schema Registry
   (/subjects/orders.events-value/versions) to register/validate compatibility.
3. Schema Registry returns a 4-byte integer schema ID (e.g., ID = 42).
4. Serializer writes wire bytes:
     [ 0x00 (1 byte magic) | 0x0000002A (4-byte big-endian ID=42) | Avro binary payload ]
5. Broker stores those exact bytes (only 5 bytes overhead per record!).
6. Consumer's KafkaAvroDeserializer reads bytes 1..4 (ID=42), fetches schema #42 once
   from Schema Registry (caches locally), and deserializes safely into target class.
```

In production, configure `auto.register.schemas=false` and `use.latest.version=true` on producers so schemas must pass CI/CD compatibility checks before deployment rather than auto-registering ad-hoc mutations at runtime.

---

## 9. ProducerInterceptor

`org.apache.kafka.clients.producer.ProducerInterceptor<K, V>` hooks cleanly into every `KafkaProducer.send()` lifecycle across an entire microservice without duplicating boilerplate at every call site:

- **`onSend(ProducerRecord<K, V> record)`**: Executes on the caller thread **before** key/value serialization and partitioning. Use it to attach standardized headers (`correlation-id`, `source-service`, `schema-version`, OpenTelemetry `traceparent`), mask PII fields, or increment client-side send counters.
- **`onAcknowledgement(RecordMetadata metadata, Exception exception)`**: Executes after broker acknowledgement (on the `Sender` thread) or upon failure. Ideal for end-to-end delivery latency histograms and structured failure auditing.
- **Safety Notes**: Exceptions thrown inside interceptors are caught and logged by `KafkaProducer` so an instrumentation bug does not crash business writes. Keep `onAcknowledgement()` strictly non-blocking!

---

## 10. Complete Runnable Java Producer

Below is a complete, production-structured Java project using **Kafka Clients 3.7.0** and **Jackson 2.17.2**, demonstrating:
- Custom `Partitioner` (VIP priority tenant routing + Murmur2 fallback)
- Custom `ProducerInterceptor` (correlation header injection + audit timing)
- Custom Jackson `JsonSerializer<T>`
- Synchronous send (`.get()`), Asynchronous send with `Callback` (retriable vs non-retriable error handling), and Graceful Shutdown.

### `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example.kafka</groupId>
    <artifactId>kafka-producer-demo</artifactId>
    <version>1.0.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.apache.kafka</groupId>
            <artifactId>kafka-clients</artifactId>
            <version>3.7.0</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.17.2</version>
        </dependency>
        <dependency>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-simple</artifactId>
            <version>2.0.13</version>
        </dependency>
    </dependencies>
</project>
```

### `OrderEvent.java`

```java
package com.example.kafka.producer;

import java.math.BigDecimal;

public record OrderEvent(
        String orderId,
        String customerId,
        String tenantTier,
        BigDecimal amount,
        long createdAtEpochMs
) {
}
```

### `JsonSerializer.java`

```java
package com.example.kafka.producer;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Serializer;

public class JsonSerializer<T> implements Serializer<T> {

    private final ObjectMapper objectMapper = new ObjectMapper();

    @Override
    public byte[] serialize(String topic, T data) {
        if (data == null) {
            return null; // Preserves null tombstones for compacted topics
        }
        try {
            return objectMapper.writeValueAsBytes(data);
        } catch (Exception ex) {
            throw new SerializationException("Failed to serialize JSON payload for topic " + topic, ex);
        }
    }
}
```

### `TenantPriorityPartitioner.java`

```java
package com.example.kafka.producer;

import org.apache.kafka.clients.producer.Partitioner;
import org.apache.kafka.common.Cluster;
import org.apache.kafka.common.PartitionInfo;
import org.apache.kafka.common.utils.Utils;

import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.Map;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * Routes keys prefixed with "VIP-" strictly to partition 0 (dedicated lane)
 * when multiple partitions exist, and spreads standard keys via murmur2 across
 * the remaining partitions.
 */
public class TenantPriorityPartitioner implements Partitioner {

    private final AtomicInteger nullKeyCounter = new AtomicInteger(0);

    @Override
    public int partition(String topic, Object key, byte[] keyBytes,
                         Object value, byte[] valueBytes, Cluster cluster) {
        List<PartitionInfo> partitions = cluster.partitionsForTopic(topic);
        int numPartitions = partitions.size();
        if (numPartitions <= 1) {
            return 0;
        }

        if (keyBytes == null) {
            // Spread keyless events across standard partitions 1..N-1
            return 1 + (Math.abs(nullKeyCounter.getAndIncrement()) % (numPartitions - 1));
        }

        String keyStr = (key instanceof String s) ? s : new String(keyBytes, StandardCharsets.UTF_8);
        if (keyStr.startsWith("VIP-")) {
            return 0;
        }

        int standardPartitions = numPartitions - 1;
        return 1 + (Utils.toPositive(Utils.murmur2(keyBytes)) % standardPartitions);
    }

    @Override
    public void close() {
    }

    @Override
    public void configure(Map<String, ?> configs) {
    }
}
```

### `CorrelationInterceptor.java`

```java
package com.example.kafka.producer;

import org.apache.kafka.clients.producer.ProducerInterceptor;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;

import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.UUID;

public class CorrelationInterceptor<K, V> implements ProducerInterceptor<K, V> {

    private String serviceName = "unknown-service";

    @Override
    public void configure(Map<String, ?> configs) {
        Object configured = configs.get("interceptor.service.name");
        if (configured != null) {
            this.serviceName = configured.toString();
        }
    }

    @Override
    public ProducerRecord<K, V> onSend(ProducerRecord<K, V> record) {
        if (record.headers().lastHeader("correlation-id") == null) {
            record.headers().add("correlation-id",
                    UUID.randomUUID().toString().getBytes(StandardCharsets.UTF_8));
        }
        record.headers().add("producer-service",
                serviceName.getBytes(StandardCharsets.UTF_8));
        return record;
    }

    @Override
    public void onAcknowledgement(RecordMetadata metadata, Exception exception) {
        if (exception != null) {
            System.err.printf("[Interceptor] Delivery failed: %s%n", exception.getMessage());
        }
    }

    @Override
    public void close() {
    }
}
```

### `ProductionOrderProducer.java`

```java
package com.example.kafka.producer;

import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;
import org.apache.kafka.common.errors.RetriableException;
import org.apache.kafka.common.serialization.StringSerializer;

import java.math.BigDecimal;
import java.time.Duration;
import java.util.Properties;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutionException;

public class ProductionOrderProducer {

    private static final String TOPIC = "orders.events";

    public static KafkaProducer<String, OrderEvent> createProducer(String bootstrapServers) {
        Properties props = new Properties();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ProducerConfig.CLIENT_ID_CONFIG, "order-service-producer-01");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, JsonSerializer.class.getName());

        // Durability & Idempotence (all 3 required together in production)
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);
        props.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE);
        props.put(ProducerConfig.RETRY_BACKOFF_MS_CONFIG, 100);
        props.put(ProducerConfig.REQUEST_TIMEOUT_MS_CONFIG, 30_000);
        props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 120_000);

        // Batching, Compression & Memory Backpressure
        props.put(ProducerConfig.BATCH_SIZE_CONFIG, 65_536);       // 64 KB
        props.put(ProducerConfig.LINGER_MS_CONFIG, 10);            // Wait up to 10ms to fill batch
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");
        props.put(ProducerConfig.BUFFER_MEMORY_CONFIG, 33_554_432L); // 32 MB
        props.put(ProducerConfig.MAX_BLOCK_MS_CONFIG, 10_000L);

        // Custom Partitioner & Interceptor
        props.put(ProducerConfig.PARTITIONER_CLASS_CONFIG, TenantPriorityPartitioner.class.getName());
        props.put(ProducerConfig.INTERCEPTOR_CLASSES_CONFIG, CorrelationInterceptor.class.getName());
        props.put("interceptor.service.name", "order-checkout-api");

        return new KafkaProducer<>(props);
    }

    public static void main(String[] args) throws InterruptedException, ExecutionException {
        KafkaProducer<String, OrderEvent> producer = createProducer("localhost:9092");

        // Graceful shutdown hook flushes buffered batches before JVM exit
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            System.out.println("Shutting down KafkaProducer gracefully...");
            producer.close(Duration.ofSeconds(15));
            System.out.println("KafkaProducer closed.");
        }));

        // 1. Synchronous Send (blocks until broker acks — use only when strict immediate confirmation required)
        OrderEvent vipOrder = new OrderEvent(
                "ord-9001", "VIP-cust-01", "ENTERPRISE",
                new BigDecimal("1499.00"), System.currentTimeMillis());
        ProducerRecord<String, OrderEvent> syncRecord =
                new ProducerRecord<>(TOPIC, vipOrder.customerId(), vipOrder);

        RecordMetadata syncMeta = producer.send(syncRecord).get();
        System.out.printf("[SYNC] Written to topic=%s partition=%d offset=%d timestamp=%d%n",
                syncMeta.topic(), syncMeta.partition(), syncMeta.offset(), syncMeta.timestamp());

        // 2. Asynchronous Send with Callback (recommended high-throughput pattern)
        int asyncCount = 10;
        CountDownLatch latch = new CountDownLatch(asyncCount);

        for (int i = 1; i <= asyncCount; i++) {
            String customerKey = "cust-" + (100 + (i % 4));
            OrderEvent event = new OrderEvent(
                    "ord-" + (1000 + i),
                    customerKey,
                    "STANDARD",
                    new BigDecimal("45.50").multiply(BigDecimal.valueOf(i)),
                    System.currentTimeMillis());

            ProducerRecord<String, OrderEvent> record = new ProducerRecord<>(TOPIC, customerKey, event);

            producer.send(record, (metadata, exception) -> {
                try {
                    if (exception == null) {
                        System.out.printf("[ASYNC] key=%s -> partition=%d offset=%d%n",
                                customerKey, metadata.partition(), metadata.offset());
                    } else if (exception instanceof RetriableException) {
                        // Sender already exhausted delivery.timeout.ms retrying transient failures
                        System.err.printf("[ASYNC][EXHAUSTED_RETRIES] key=%s err=%s%n",
                                customerKey, exception.getMessage());
                    } else {
                        // Non-retriable error (e.g., RecordTooLargeException, SerializationException): route to DLQ/alert
                        System.err.printf("[ASYNC][FATAL] key=%s err=%s%n",
                                customerKey, exception.getMessage());
                    }
                } finally {
                    latch.countDown();
                }
            });
        }

        // Wait for async callbacks to complete, then flush and close cleanly
        latch.await();
        producer.flush();
        producer.close(Duration.ofSeconds(10));
    }
}
```

---

## 11. Complete Runnable Python Producer

In Python, **`confluent-kafka`** wraps the high-performance C `librdkafka` library, implementing the exact same accumulator, batching, compression, and idempotency model natively in C threads.

Install dependency: `pip install confluent-kafka==2.6.0`

Save as `order_producer.py` (ensure topic `orders.events` exists from Module 1):

```python
import json
import signal
import sys
import time
import uuid
from typing import Any, Optional

from confluent_kafka import KafkaError, KafkaException, Message, Producer


class OrderProducer:
    def __init__(self, bootstrap_servers: str = "localhost:9092") -> None:
        self._running = True
        self._delivered_count = 0
        self._error_count = 0

        conf: dict[str, Any] = {
            "bootstrap.servers": bootstrap_servers,
            "client.id": "python-order-producer-01",
            # Durability & Idempotence
            "acks": "all",
            "enable.idempotence": True,
            "max.in.flight.requests.per.connection": 5,
            "retries": 2147483647,
            "retry.backoff.ms": 100,
            "message.timeout.ms": 120000,  # Equivalent to Java delivery.timeout.ms
            "request.timeout.ms": 30000,
            # Batching & Compression
            "linger.ms": 10,
            "batch.size": 65536,           # 64 KB
            "compression.type": "zstd",
            "queue.buffering.max.kbytes": 32768,  # 32 MB buffer
        }
        self._producer = Producer(conf)

    def _on_delivery(self, err: Optional[KafkaError], msg: Message) -> None:
        """Invoked asynchronously when poll() or flush() processes broker acks."""
        if err is not None:
            self._error_count += 1
            print(
                f"[DELIVERY_ERROR] topic={msg.topic()} key={msg.key()} "
                f"code={err.code()} fatal={err.fatal()} reason={err.str()}",
                file=sys.stderr,
            )
            return

        self._delivered_count += 1
        print(
            f"[DELIVERED] topic={msg.topic()} partition={msg.partition()} "
            f"offset={msg.offset()} key={msg.key().decode('utf-8') if msg.key() else None}"
        )

    def send_event(self, topic: str, key: str, payload: dict[str, Any]) -> None:
        serialized_value = json.dumps(payload).encode("utf-8")
        headers = [
            ("correlation-id", str(uuid.uuid4())),
            ("content-type", "application/json"),
        ]

        while self._running:
            try:
                self._producer.produce(
                    topic=topic,
                    key=key.encode("utf-8"),
                    value=serialized_value,
                    headers=headers,
                    on_delivery=self._on_delivery,
                )
                # Serve completed delivery callbacks without blocking
                self._producer.poll(0)
                return
            except BufferError:
                # Local librdkafka queue is full; block briefly so background thread drains batches
                print("[BACKPRESSURE] Producer queue full; polling to drain...", file=sys.stderr)
                self._producer.poll(0.2)
            except KafkaException as exc:
                print(f"[PRODUCE_EXCEPTION] Failed immediately: {exc}", file=sys.stderr)
                raise

    def flush_and_close(self, timeout_sec: float = 15.0) -> None:
        self._running = False
        remaining = self._producer.flush(timeout=timeout_sec)
        if remaining > 0:
            print(
                f"[SHUTDOWN_WARNING] {remaining} message(s) still buffered after {timeout_sec}s flush!",
                file=sys.stderr,
            )
        print(
            f"Producer shutdown complete. delivered={self._delivered_count}, errors={self._error_count}"
        )


def main() -> None:
    producer = OrderProducer("localhost:9092")

    def handle_signal(signum: int, _frame: Any) -> None:
        print(f"\nReceived signal {signum}; flushing buffered records...")
        producer.flush_and_close()
        sys.exit(0)

    signal.signal(signal.SIGINT, handle_signal)
    signal.signal(signal.SIGTERM, handle_signal)

    try:
        for idx in range(1, 21):
            customer_id = f"cust-{100 + (idx % 5)}"
            event = {
                "orderId": f"py-ord-{idx}",
                "customerId": customer_id,
                "amount": round(19.99 * idx, 2),
                "createdAtMs": int(time.time() * 1000),
            }
            producer.send_event("orders.events", customer_id, event)
    finally:
        producer.flush_and_close(timeout_sec=15.0)


if __name__ == "__main__":
    main()
```

Run it directly against the Module 1 Docker cluster:

```bash
python order_producer.py
```

---

## 12. Producer Metrics and Observability

You should never deploy a producer to production without alerting on buffer saturation, retry storms, and batch efficiency. `KafkaProducer` publishes dozens of MBeans under `kafka.producer:type=producer-metrics,client-id=<client.id>`.

### Critical Producer Metrics

| Metric Name | What It Measures | Healthy Behavior & Alert Signal |
|---|---|---|
| **`record-send-rate`** | Records transmitted per second to brokers. | Baseline traffic volume; sudden drops indicate upstream stalls or buffer blocking. |
| **`record-error-rate`** | Permanently failed records per second (after retries exhausted or non-retriable). | **Alert if > 0.** Indicates broker outage (`NotEnoughReplicas`), auth error, or oversized payload. |
| **`record-retry-rate`** | Retried batches per second. | Occasional spikes during rolling upgrades are normal; sustained non-zero values indicate ISR instability or network drops. |
| **`batch-size-avg`** | Average bytes per `ProduceRequest` batch sent. | Low values (near single-record size) mean `linger.ms=0` or too many partitions starving batch fill. |
| **`compression-rate-avg`** | Compressed size / uncompressed size (`0.25` = 75% savings). | Values near `1.0` with `zstd`/`lz4` indicate tiny batches or already-compressed data. |
| **`request-latency-avg`** | Average RTT from `ProduceRequest` send to broker ACK (ms). | Spikes signal slow broker disks or ISR follower replication lag (`acks=all`). |
| **`buffer-available-bytes`** | Free bytes left in `RecordAccumulator` (`buffer.memory`). | **Critical alert if approaching `0`.** Producer cannot flush as fast as application emits. |
| **`bufferpool-wait-time-total`** | Cumulative nanoseconds application threads blocked waiting for buffer space. | **Alert if > 0.** Directly translates into application tail latency (`TimeoutException` at `max.block.ms`). |

### Monitoring via JMX and Micrometer

1. **JMX (Zero-Code / Prometheus JMX Exporter)**:
   Start your Java service with `-Dcom.sun.management.jmxremote` or attach `jmx_prometheus_javaagent` matching `kafka.producer:type=producer-metrics,client-id=*,*` to export all metrics straight to `/metrics` for Prometheus scraping.

2. **Programmatic Micrometer Binding (`io.micrometer:micrometer-core`)**:
   Micrometer includes `KafkaClientMetrics`, which wraps any `KafkaProducer` instance directly into Prometheus/OpenTelemetry/Datadog registries without needing JMX agents:

```java
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.binder.kafka.KafkaClientMetrics;
import org.apache.kafka.clients.producer.KafkaProducer;

public class ProducerMetricsRegistrar implements AutoCloseable {

    private final KafkaClientMetrics kafkaClientMetrics;

    public ProducerMetricsRegistrar(KafkaProducer<?, ?> producer, MeterRegistry meterRegistry) {
        // Automatically binds record-send-rate, record-error-rate, buffer-available-bytes, etc.
        this.kafkaClientMetrics = new KafkaClientMetrics(producer);
        this.kafkaClientMetrics.bindTo(meterRegistry);
    }

    @Override
    public void close() {
        this.kafkaClientMetrics.close();
    }
}
```
