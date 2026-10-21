# Apache Kafka Streams and Spring for Apache Kafka

## 1. What Is Kafka Streams

Apache Kafka Streams is a client-side Java library (`org.apache.kafka:kafka-streams`) for building real-time, fault-tolerant stream processing applications and microservices whose input, intermediate, and output data reside in Apache Kafka. Unlike distributed processing engines that require deploying and operating a separate cluster of resource managers, coordinators, and worker daemons, a Kafka Streams application runs directly inside your standard JVM application process—packaged as a plain JAR, Spring Boot service, Docker container, or Kubernetes Deployment.

Every record is processed continuously one-at-a-time as it arrives rather than being buffered into micro-batches. Internally, Kafka Streams embeds standard `KafkaConsumer` and `KafkaProducer` instances, coordinates partition ownership using Kafka's own consumer group protocol (specifically `StreamsPartitionAssignor`), persists local state inside an embedded RocksDB key-value engine, and achieves fault tolerance by replicating state mutations to compacted Kafka changelog topics. Scaling out simply means launching additional instances of your application with the same `application.id`; Kafka automatically rebalances stream tasks and migrates or warms up state across instances.

Key capabilities include:

- **Stateful stream processing**: Persistent local `KeyValueStore`, `WindowStore`, and `SessionStore` instances backed by RocksDB and Kafka changelog topics.
- **Event-time windowing**: Tumbling, hopping, sliding, and session windows with configurable grace periods for out-of-order and late-arriving records.
- **Stream and table joins**: Inner, left, and outer joins across `KStream`, `KTable`, and `GlobalKTable` abstractions.
- **Exactly-once semantics (EOS)**: Atomic read-process-write execution across input offsets, state store changelogs, and output topics via `processing.guarantee=exactly_once_v2`.
- **Interactive queries**: Direct read-only queries against local RocksDB state stores combined with metadata discovery to route queries across distributed application instances.

### When to Choose Kafka Streams vs. Apache Flink vs. Spark Structured Streaming

Selecting the right stream processing engine depends on your infrastructure footprint, state scale, source/sink heterogeneity, and latency requirements.

| Dimension | Kafka Streams | Apache Flink | Spark Structured Streaming |
| :--- | :--- | :--- | :--- |
| **Deployment model** | Embedded Java library; runs inside your microservice process | Dedicated cluster (JobManager + TaskManagers) on YARN/K8s | Dedicated cluster (Driver + Executors) on YARN/K8s/Databricks |
| **Execution model** | Continuous record-by-record | Continuous record-by-record with asynchronous Chandy-Lamport checkpoints | Micro-batch by default (continuous mode is experimental/limited) |
| **Primary I/O boundary** | Kafka in, Kafka out (external systems integrated via Kafka Connect) | Heterogeneous sources/sinks (Kafka, Pulsar, S3, Iceberg, JDBC, Kinesis) | Unified batch + stream across Delta/Iceberg, HDFS, S3, Kafka, JDBC |
| **Latency** | Single-digit milliseconds | Single-digit milliseconds | Typically 100ms to seconds (micro-batch scheduling overhead) |
| **State management** | Embedded RocksDB + Kafka changelog topics | Embedded RocksDB/HashMap + distributed snapshots to S3/HDFS/GCS | State store backed by HDFS/S3 checkpoints |
| **Advanced analytics / CEP** | DSL + low-level Processor API; basic pattern matching via custom processors | Native Complex Event Processing (CEP), rich Flink SQL, iterative graphs | Unified DataFrame/SQL engine, MLlib, batch backfill parity |
| **Operational complexity** | Minimal (only JVM processes + existing Kafka cluster) | Moderate to high (checkpoint storage, JobManager HA, TaskManager tuning) | Moderate to high (Spark cluster management, driver OOM tuning) |
| **Best fit** | Event-driven microservices, real-time enrichment, aggregations, Kafka-to-Kafka pipelines | Massive multi-terabyte state, complex CEP, multi-source joins, Flink SQL platforms | Organizations already operating Spark for lakehouse ETL wanting unified batch/stream |

**Rule of thumb**: Choose **Kafka Streams** when your data already lives in Kafka, your team builds JVM microservices, and you want zero extra cluster infrastructure. Choose **Apache Flink** when you need complex event processing (CEP), multi-source non-Kafka joins, massive cluster-managed state exceeding single-node disk capacity, or enterprise Flink SQL. Choose **Spark Structured Streaming** when combining streaming ingestion with lakehouse batch processing on an existing Spark platform.

---

## 2. Core Abstractions

Kafka Streams models continuous data through the **stream-table duality**: every event stream can be viewed as a changelog of a table, and every table's mutations can be observed as a stream of updates.

### KStream<K, V>

A `KStream` is an abstraction of an unbounded, **append-only** (insert-only) record stream. Every record represents a self-contained, immutable fact. Receiving two records with the same key does not overwrite the first; both remain independent events in the stream.

For example, in an e-commerce payment stream:
- `("acct-42", +50.00)`
- `("acct-42", -20.00)`

Both events exist independently in the `KStream`. Aggregating them produces `+30.00`, whereas treating them as a `KTable` would overwrite `+50.00` with `-20.00`.

### KTable<K, V>

A `KTable` is an abstraction of a **changelog (upsert) stream** representing the current state of a keyed dataset at a point in time. Each record updates or inserts the value for its key:
- If key `K` receives non-null value `V2`, `V2` overwrites any previous value `V1` for key `K`.
- If key `K` receives a `null` value (a **tombstone**), key `K` is deleted from the table's underlying state store.

A `KTable` is **partitioned** across application instances just like its source Kafka topic. If topic `customers` has 12 partitions and you run 3 instances of your Kafka Streams app, each instance maintains roughly 4 partitions in its local RocksDB state store. When a `KTable` is materialized (given a store name via `Materialized.as(...)` or involved in a join/aggregation), Kafka Streams backs its local store with an internal compacted changelog topic (unless sourced directly from a topic where optimization reuses the input topic).

### GlobalKTable<K, V>

A `GlobalKTable` is also an upsert changelog abstraction, but it is **not partitioned across instances**. Instead, a dedicated `GlobalStreamThread` in every single application instance consumes **all partitions** of the source topic and stores a complete replica of the entire dataset locally in RocksDB.

Architectural trade-offs of `GlobalKTable`:
- **Advantage**: Joins between a `KStream` and a `GlobalKTable` do not require co-partitioning and can join on arbitrary non-key attributes via a `KeyValueMapper`.
- **Cost**: Local disk and memory consumption scales with the total dataset size on every instance, and startup/recovery must consume all partitions of the source topic. Unlike a `KTable`, a `GlobalKTable` does not create a separate internal changelog topic; it recovers directly by replaying its source Kafka topic (which should therefore use `cleanup.policy=compact`).
- **Rule of thumb**: Use `GlobalKTable` for small-to-medium, slowly changing reference datasets (currencies, countries, product catalogs, feature flags) and `KTable` for large, high-churn datasets (user balances, order state, inventory).

### StreamsBuilder

`StreamsBuilder` is the high-level DSL factory used to declare input sources (`stream()`, `table()`, `globalTable()`), chain transformations, and construct the immutable `Topology` via `builder.build()`.

```java
package com.example.streams.abstractions;

import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.common.utils.Bytes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.GlobalKTable;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.KTable;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.state.KeyValueStore;

public class AbstractionsTopologyExample {

    public static Topology buildTopology() {
        StreamsBuilder builder = new StreamsBuilder();

        // KStream: every payment event is an independent record
        KStream<String, String> paymentEvents = builder.stream(
            "payment-events",
            Consumed.with(Serdes.String(), Serdes.String())
        );

        // KTable: partitioned latest state per customer key, materialized into RocksDB
        KTable<String, String> customerStatus = builder.table(
            "customer-status",
            Consumed.with(Serdes.String(), Serdes.String()),
            Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("customer-status-store")
                .withKeySerde(Serdes.String())
                .withValueSerde(Serdes.String())
        );

        // GlobalKTable: fully replicated reference lookup on every instance
        GlobalKTable<String, String> currencyRates = builder.globalTable(
            "currency-rates",
            Consumed.with(Serdes.String(), Serdes.String()),
            Materialized.<String, String, KeyValueStore<Bytes, byte[]>>as("currency-rates-store")
                .withKeySerde(Serdes.String())
                .withValueSerde(Serdes.String())
        );

        // Convert a KTable's changelog updates back into an append-only KStream
        customerStatus.toStream().to("customer-status-audit", Produced.with(Serdes.String(), Serdes.String()));

        // Simple stateless pass-through on paymentEvents
        paymentEvents
            .filter((key, value) -> value != null && !value.isBlank())
            .to("validated-payments", Produced.with(Serdes.String(), Serdes.String()));

        // Ensure currencyRates is referenced in topology
        paymentEvents
            .join(
                currencyRates,
                (paymentKey, paymentValue) -> extractCurrencyCode(paymentValue),
                (paymentValue, rateValue) -> paymentValue + "|rate=" + rateValue
            )
            .to("payments-with-rates", Produced.with(Serdes.String(), Serdes.String()));

        return builder.build();
    }

    private static String extractCurrencyCode(String payload) {
        int idx = payload.indexOf("currency=");
        if (idx < 0) {
            return "USD";
        }
        String sub = payload.substring(idx + "currency=".length());
        int comma = sub.indexOf(',');
        return comma >= 0 ? sub.substring(0, comma) : sub;
    }
}
```

---

## 3. Stream Processing Topology

A **Processor Topology** is a Directed Acyclic Graph (DAG) of processing nodes connected by record streams. Every topology consists of three node roles:

1. **Source Processors**: Root nodes with no upstream processors. They consume byte arrays from one or more Kafka topics, invoke configured deserializers, extract event timestamps via `TimestampExtractor`, and forward typed records downstream.
2. **Stream Processors**: Intermediate nodes performing stateless transformations (`filter`, `map`, `flatMap`) or stateful computations (`aggregate`, `count`, `join`) backed by local state stores.
3. **Sink Processors**: Terminal nodes with no downstream processors. They invoke serializers and produce records back to target Kafka topics via the underlying `KafkaProducer`.

### Sub-Topologies and Repartitioning

When you call a key-changing operation—such as `selectKey`, `map`, or `flatMap`—Kafka Streams marks the stream as requiring repartitioning (`repartitionRequired = true`). If a **stateful** operation (`groupByKey`, `count`, `aggregate`, or `join`) follows a key-changing operation, Kafka Streams automatically inserts an internal **repartition topic** (`<application.id>-<node>-repartition`) with a Sink Processor at the end of Sub-topology 0 and a Source Processor at the start of Sub-topology 1. This guarantees that all records sharing the new key are hashed to the same partition and therefore processed by the same `StreamTask`.

Calling `topology.describe()` prints the full DAG including sub-topologies, source topics, sink topics, repartition topics, and attached state stores. Always inspect `topology.describe()` during code reviews to spot unintended repartition topics caused by using `map()` instead of `mapValues()` or `groupBy()` instead of `groupByKey()`.

### Stateless vs. Stateful Operations

- **Stateless operations** require no local storage and operate solely on the current record:
  - `filter` / `filterNot`: drop or retain records by predicate.
  - `map`: transform key and value; marks stream for repartitioning.
  - `mapValues`: transform value only; preserves key and avoids repartitioning.
  - `flatMap` / `flatMapValues`: emit zero, one, or many output records per input record.
  - `peek`: execute a side-effect (such as structured logging or metrics increment) without altering the stream.
  - `selectKey`: assign a new key; marks stream for repartitioning.
  - `split` / `branch`: route records into named sub-streams based on predicates (`KStream.split().branch(..., Branched.as(...))`).
  - `merge`: combine two `KStream`s of identical key/value types into one stream (note: ordering across merged streams is best-effort based on record timestamps).
- **Stateful operations** maintain state across records in RocksDB/in-memory stores:
  - `groupByKey()` / `groupBy(...)` followed by `count()`, `reduce()`, or `aggregate()`.
  - `windowedBy(...)` followed by `count()`, `reduce()`, or `aggregate()`.
  - `join()`, `leftJoin()`, `outerJoin()`.

```java
package com.example.streams.topology;

import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.KeyValue;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Branched;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Grouped;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Named;
import org.apache.kafka.streams.kstream.Produced;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.util.Arrays;
import java.util.Map;

public class StatelessAndStatefulTopology {

    private static final Logger LOG = LoggerFactory.getLogger(StatelessAndStatefulTopology.class);

    public static Topology build() {
        StreamsBuilder builder = new StreamsBuilder();

        KStream<String, String> rawOrders = builder.stream(
            "raw-orders",
            Consumed.with(Serdes.String(), Serdes.String())
        );

        // 1. peek + filter + mapValues (key preserved: NO repartition required)
        KStream<String, String> normalized = rawOrders
            .peek((key, val) -> LOG.debug("Received key={} payload={}", key, val))
            .filter((key, val) -> val != null && val.contains(":"))
            .mapValues(val -> val.trim().toUpperCase());

        // 2. split / branch into high-value vs standard orders
        Map<String, KStream<String, String>> branches = normalized
            .split(Named.as("order-tier-"))
            .branch(
                (key, val) -> val.startsWith("VIP:"),
                Branched.as("vip")
            )
            .defaultBranch(Branched.as("standard"));

        KStream<String, String> vipOrders = branches.get("order-tier-vip");
        KStream<String, String> standardOrders = branches.get("order-tier-standard");

        // 3. selectKey + flatMapValues + merge
        KStream<String, String> taggedVip = vipOrders
            .selectKey((oldKey, val) -> "VIP-" + oldKey)
            .flatMapValues(val -> Arrays.asList(val.split(";")));

        KStream<String, String> taggedStandard = standardOrders
            .map((oldKey, val) -> KeyValue.pair("STD-" + oldKey, val));

        KStream<String, String> combined = taggedVip.merge(taggedStandard);

        // 4. Stateful count after key change: triggers automatic internal repartition topic
        combined
            .groupByKey(Grouped.with(Serdes.String(), Serdes.String()))
            .count(Materialized.as("order-tag-counts"))
            .toStream()
            .to("order-tag-counts-out", Produced.with(Serdes.String(), Serdes.Long()));

        Topology topology = builder.build();
        LOG.info("Topology DAG:\n{}", topology.describe());
        return topology;
    }
}
```

---

## 4. Stateful Operations and State Stores

Every stateful operator in Kafka Streams delegates persistence to a **StateStore** attached to a `StreamTask`. Because each `StreamTask` owns a disjoint set of input partitions and runs single-threadedly inside one `StreamThread`, state stores experience zero lock contention across threads.

### RocksDB Architecture and Store Types

By default, Kafka Streams embeds **RocksDB**, an LSM-tree (Log-Structured Merge-tree) persistent key-value storage engine written in C++ and accessed via JNI:

1. Writes land in an in-memory **MemTable** (and a local WAL if enabled, though Kafka Streams relies on the changelog topic rather than RocksDB's WAL for recovery).
2. When a MemTable fills, it flushes sequentially to disk as immutable **SSTable** (Sorted String Table) files inside `state.dir/<application.id>/<task-id>/<store-name>/`.
3. Background compaction merges SSTables, deduplicates overwritten keys, and purges tombstones.
4. Reads consult the MemTable first, then an in-memory **Block Cache** (LRU cache of uncompressed SSTable data blocks), and finally Bloom filters/SSTables on disk.

Kafka Streams provides three primary state store interfaces:
- `KeyValueStore<K, V>`: Point lookups, range scans, and updates by key (used by `count`, `reduce`, `aggregate`, `KTable`).
- `WindowStore<K, V>`: Time-segmented RocksDB instances storing `(key, windowStartTimestamp) -> value` pairs. Older time segments are dropped wholesale as retention expires (`retentionPeriod`), avoiding expensive point deletes.
- `SessionStore<K, AGG>`: Stores `(key, windowStart, windowEnd) -> aggregate` for variable-length session windows and supports `findSessions(key, earliestSessionEndTime, latestSessionStartTime)` queries.

### Record Caching

Kafka Streams maintains an in-memory **record cache** (`statestore.cache.max.bytes`, formerly `cache.max.bytes.buffering`, default 10 MB per `KafkaStreams` instance divided across threads/stores). When enabled:
- Multiple updates to the same key in a `KTable` or aggregation are coalesced in memory before being emitted downstream or flushed to the changelog topic.
- Downstream operators and sink topics see reduced write amplification.
- Setting `statestore.cache.max.bytes=0` disables caching and emits every intermediate state change immediately, reducing latency at the expense of higher downstream and changelog traffic.

### Changelog Topics and Standby Replicas

Because local container or VM disks are ephemeral, every persistent state store is backed by an internal Kafka **changelog topic** (`<application.id>-<storeName>-changelog`):
- For `KeyValueStore`, the changelog uses `cleanup.policy=compact`.
- For `WindowStore` and `SessionStore`, the changelog uses `cleanup.policy=compact,delete` with `retention.ms` matching the store's retention period so expired windows are reclaimed on the brokers.

When a task moves to a new instance during a crash or scale-out:
- Without standby replicas, the new owner must read the entire changelog topic from offset 0 into a fresh RocksDB directory before processing resumes—causing minutes or hours of downtime for multi-gigabyte stores.
- Setting `num.standby.replicas=1` (or `2`) instructs Kafka Streams to schedule `StandbyTask`s on other healthy instances. Standby tasks continuously tail the changelog topic and keep warm local RocksDB copies ready. Combined with `StreamsPartitionAssignor` stateful assignment (`acceptable.recovery.lag` and `max.warmup.replicas`), failover completes rapidly and stateful scaling warms up new instances without blocking active traffic.

### Custom RocksDB Tuning and Interactive Queries

You can customize RocksDB memory limits (critical in containers so native C++ off-heap RocksDB memory does not trigger cgroup OOM kills!) via `RocksDBConfigSetter`, and query live state stores across instances via **Interactive Queries**:

```java
package com.example.streams.state;

import org.apache.kafka.streams.state.RocksDBConfigSetter;
import org.rocksdb.BlockBasedTableConfig;
import org.rocksdb.CompressionType;
import org.rocksdb.LRUCache;
import org.rocksdb.Options;

import java.util.Map;

public class BoundedRocksDBConfigSetter implements RocksDBConfigSetter {

    // Share one bounded 128 MB block cache across all RocksDB stores in the JVM
    private static final org.rocksdb.Cache SHARED_BLOCK_CACHE = new LRUCache(128 * 1024 * 1024L);

    @Override
    public void setConfig(String storeName, Options options, Map<String, Object> configs) {
        BlockBasedTableConfig tableConfig = new BlockBasedTableConfig();
        tableConfig.setBlockCache(SHARED_BLOCK_CACHE);
        tableConfig.setBlockSize(16 * 1024L);
        tableConfig.setCacheIndexAndFilterBlocks(true);
        tableConfig.setPinL0FilterAndIndexBlocksInCache(true);

        options.setTableFormatConfig(tableConfig);
        options.setCompressionType(CompressionType.LZ4_COMPRESSION);
        options.setMaxWriteBufferNumber(3);
        options.setWriteBufferSize(16 * 1024 * 1024L);
    }

    @Override
    public void close(String storeName, Options options) {
        // Shared cache lifecycle spans the JVM process; per-store options need no extra close here
    }
}
```

---

## 5. Windowing

Windowing groups records sharing the same key into finite time buckets for aggregations and joins. Kafka Streams offers four distinct window models, all driven by **event time** (unless configured with `WallclockTimestampExtractor`).

### 1. Tumbling Windows

Tumbling windows are **fixed-size, non-overlapping, gap-less** intervals aligned to Unix epoch (`[0, size)`, `[size, 2*size)`, ...). Every record timestamp falls into **exactly one** window.

- **API**: `TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(5))` or `TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1))`.
- **Use case**: Per-minute request counts, 5-minute revenue rollups, hourly billing summaries.

### 2. Hopping Windows

Hopping windows are **fixed-size, overlapping** intervals defined by a window `size` and a smaller `advance` (hop) interval, also epoch-aligned. A single record typically belongs to `ceil(size / advance)` windows.

- **API**: `TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)).advanceBy(Duration.ofMinutes(1))`.
- **Example**: 5-minute window advancing every 1 minute creates `[00:00, 00:05)`, `[00:01, 00:06)`, `[00:02, 00:07)`.
- **Use case**: Moving averages, rolling error-rate spikes evaluated every minute over the trailing 5 minutes.

### 3. Sliding Windows

Kafka Streams uses the term "sliding window" in two distinct places:
1. **Windowed aggregations (`SlidingWindows`)**: Unlike epoch-aligned tumbling/hopping windows, `SlidingWindows.ofTimeDifferenceWithNoGrace(Duration.ofMinutes(5))` (or `.ofTimeDifferenceAndGrace(...)`) creates windows aligned to **actual record timestamps**. A new window starts/ends precisely when a record enters or exits the `[t - size, t]` horizon, ensuring only distinct window contents are computed instead of empty fixed ticks.
2. **Stream-Stream joins (`JoinWindows`)**: `JoinWindows.ofTimeDifferenceWithNoGrace(Duration.ofMinutes(5))` matches a record in stream A at timestamp `tA` with any record in stream B having the same key whose timestamp `tB` satisfies `|tA - tB| <= 5 minutes` (or asymmetric bounds via `.before()` and `.after()`).

- **Use case**: Fraud velocity checks ("more than 3 failed logins within any 5-minute sliding span") and correlating click-to-purchase events within 5 minutes.

### 4. Session Windows

Session windows are **variable-size, activity-driven** windows bounded by an **inactivity gap**. There are no fixed epochs or fixed durations:
- If consecutive events for key `K` arrive within the inactivity gap (e.g., 5 minutes), they merge into a continuous session whose end timestamp extends dynamically.
- If a gap exceeds the inactivity threshold, a new session starts.
- Because late or out-of-order events can bridge two previously separate sessions into one combined session, `SessionWindowedKStream.aggregate(...)` requires both an `Aggregator` and a `Merger` (`sessionMerger`).

- **API**: `SessionWindows.ofInactivityGapWithNoGrace(Duration.ofMinutes(5))` or `.ofInactivityGapAndGrace(...)`.
- **Use case**: User browsing sessions, IoT device active cycles, support chat interactions.

### Grace Period and Late-Arriving Records

In distributed environments, network delays and upstream retries cause records to arrive out of order. A window's **grace period** specifies how long after the window's `endTime` (measured against the task's advancing **stream time**) late records are still accepted and incorporated into that window's aggregate.

- If `streamTime - windowEndTime <= gracePeriod`: the late record updates the window's aggregate and emits an updated value.
- If `streamTime - windowEndTime > gracePeriod`: the window is permanently closed, the late record is **dropped**, and the JMX metric `dropped-records-total` increments.
- Note: Setting `ofSizeWithNoGrace(...)` sets `grace = 0`, meaning any record older than the current stream time belonging to an earlier window is dropped immediately! For production event-time pipelines, always choose an explicit grace period (`ofSizeAndGrace`) matching your observed out-of-order skew.
- To emit only **one final result** once a window's end time plus grace period has elapsed (instead of emitting intermediate updates), attach `.suppress(Suppressed.untilWindowCloses(Suppressed.BufferConfig.unbounded()))`.

```java
package com.example.streams.windowing;

import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.KeyValue;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Grouped;
import org.apache.kafka.streams.kstream.KGroupedStream;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.kstream.SessionWindows;
import org.apache.kafka.streams.kstream.SlidingWindows;
import org.apache.kafka.streams.kstream.Suppressed;
import org.apache.kafka.streams.kstream.TimeWindows;

import java.time.Duration;

public class WindowingExamplesTopology {

    public static Topology build() {
        StreamsBuilder builder = new StreamsBuilder();

        KStream<String, Long> clicks = builder.stream(
            "user-clicks",
            Consumed.with(Serdes.String(), Serdes.Long())
        );

        KGroupedStream<String, Long> groupedByUser = clicks.groupByKey(
            Grouped.with(Serdes.String(), Serdes.Long())
        );

        // 1. Tumbling window: fixed 5-minute buckets with 1-minute grace, emit only final count on window close
        groupedByUser
            .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)))
            .count(Materialized.as("tumbling-clicks-store"))
            .suppress(Suppressed.untilWindowCloses(Suppressed.BufferConfig.unbounded()))
            .toStream()
            .map((windowedKey, count) -> KeyValue.pair(
                windowedKey.key() + "@" + windowedKey.window().start(),
                count
            ))
            .to("clicks-tumbling-5m", Produced.with(Serdes.String(), Serdes.Long()));

        // 2. Hopping window: 5-minute size advancing every 1 minute
        groupedByUser
            .windowedBy(
                TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1))
                    .advanceBy(Duration.ofMinutes(1))
            )
            .aggregate(
                () -> 0L,
                (key, value, agg) -> agg + value,
                Materialized.with(Serdes.String(), Serdes.Long())
            )
            .toStream()
            .map((windowedKey, sum) -> KeyValue.pair(
                windowedKey.key() + "@" + windowedKey.window().start(),
                sum
            ))
            .to("clicks-hopping-5m-1m", Produced.with(Serdes.String(), Serdes.Long()));

        // 3. Sliding window aggregation: record-aligned 5-minute time difference
        groupedByUser
            .windowedBy(SlidingWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)))
            .count(Materialized.as("sliding-clicks-store"))
            .toStream()
            .map((windowedKey, count) -> KeyValue.pair(
                windowedKey.key() + "@" + windowedKey.window().start() + "-" + windowedKey.window().end(),
                count
            ))
            .to("clicks-sliding-5m", Produced.with(Serdes.String(), Serdes.Long()));

        // 4. Session window: 5-minute inactivity gap, requires session merger
        groupedByUser
            .windowedBy(SessionWindows.ofInactivityGapAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)))
            .aggregate(
                () -> 0L,
                (key, value, agg) -> agg + value,
                (key, leftAgg, rightAgg) -> leftAgg + rightAgg,
                Materialized.with(Serdes.String(), Serdes.Long())
            )
            .toStream()
            .map((windowedKey, sessionSum) -> KeyValue.pair(
                windowedKey.key() + "@session[" + windowedKey.window().start() + "," + windowedKey.window().end() + "]",
                sessionSum
            ))
            .to("clicks-sessions", Produced.with(Serdes.String(), Serdes.Long()));

        return builder.build();
    }
}
```

---

## 6. Joins

Kafka Streams supports four join pairings across streams and tables. For every partitioned join (`KStream-KStream`, `KStream-KTable`, `KTable-KTable`), both input topics **must be co-partitioned**:
1. Same number of partitions.
2. Same partitioning strategy (default Murmur2 hash on serialized key bytes).
3. Same key type and serialization format.

If co-partitioning is violated, `StreamsBuilder.build()` throws a `TopologyException` (if detectable statically) or records with matching keys land on different tasks and silently fail to join!

### Join Types and Trigger Semantics

1. **KStream-KStream Join (Windowed)**:
   - Supports `join` (inner), `leftJoin`, and `outerJoin`.
   - Must specify `JoinWindows` (plus `StreamJoined` state store/serde configuration). Both streams buffer incoming records in internal `WindowStore`s for `windowSize + gracePeriod`.
   - Arrival on **either** side triggers a scan of the opposite window store and emits a joined record for every match within the window. For `leftJoin`/`outerJoin`, unmatched records emit with `null` on the missing side after the window + grace period expires.

2. **KStream-KTable Join (Non-Windowed Lookup)**:
   - Supports `join` (inner) and `leftJoin` (no `outerJoin`).
   - Only **stream** arrivals trigger the join by performing a point lookup against the `KTable`'s current RocksDB value for that key. Subsequent updates to the `KTable` do **not** retroactively re-emit previously joined stream records.
   - Because records on the stream and table topics arrive asynchronously, configure `max.task.idle.ms` (e.g., `1000`–`5000` ms) so a task pauses briefly if one input topic has queued records with earlier timestamps that haven't been polled yet, avoiding missed joins during startup or catch-up.

3. **KStream-GlobalKTable Join (Non-Windowed, Non-Co-Partitioned Lookup)**:
   - Supports `join` (inner) and `leftJoin`.
   - Requires **no co-partitioning** because every instance holds the entire `GlobalKTable`.
   - Accepts a `KeyValueMapper<K, V, GK>` enabling **foreign-key joins** (for example, joining an `Order` keyed by `orderId` to a `Product` table keyed by `productId`).
   - Only stream records trigger lookups; `GlobalKTable` updates do not emit outputs. Note that `GlobalStreamThread` populates the `GlobalKTable` independently of task stream time, so initial population happens before `StreamThread`s begin processing.

4. **KTable-KTable Join (Non-Windowed Changelog)**:
   - Supports `join` (inner), `leftJoin`, and `outerJoin`. Also supports foreign-key joins (`leftTable.join(rightTable, foreignKeyExtractor, joiner)`).
   - Because both inputs are materialized tables, updates or tombstones arriving on **either** side immediately recompute and emit the joined `KTable` changelog record (or tombstone when a key disappears under inner join).

```java
package com.example.streams.joins;

import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.GlobalKTable;
import org.apache.kafka.streams.kstream.JoinWindows;
import org.apache.kafka.streams.kstream.Joined;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.KTable;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.kstream.StreamJoined;

import java.time.Duration;

public class AllJoinsTopology {

    public static Topology build() {
        StreamsBuilder builder = new StreamsBuilder();

        KStream<String, String> impressions = builder.stream(
            "ad-impressions", Consumed.with(Serdes.String(), Serdes.String())
        );
        KStream<String, String> conversions = builder.stream(
            "ad-conversions", Consumed.with(Serdes.String(), Serdes.String())
        );
        KTable<String, String> userProfiles = builder.table(
            "user-profiles", Consumed.with(Serdes.String(), Serdes.String())
        );
        KTable<String, String> userLoyalty = builder.table(
            "user-loyalty", Consumed.with(Serdes.String(), Serdes.String())
        );
        GlobalKTable<String, String> campaignCatalog = builder.globalTable(
            "campaign-catalog", Consumed.with(Serdes.String(), Serdes.String())
        );

        // 1. KStream-KStream windowed left join (match conversion within 10 minutes after impression)
        impressions
            .leftJoin(
                conversions,
                (impression, conversion) -> conversion == null
                    ? impression + "|converted=false"
                    : impression + "|converted=true|" + conversion,
                JoinWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(10), Duration.ofMinutes(2)),
                StreamJoined.with(Serdes.String(), Serdes.String(), Serdes.String())
            )
            .to("ad-attribution", Produced.with(Serdes.String(), Serdes.String()));

        // 2. KStream-KTable co-partitioned enrichment join (key = userId on both topics)
        KStream<String, String> enrichedImpressions = impressions.leftJoin(
            userProfiles,
            (impression, profile) -> impression + "|profile=" + (profile != null ? profile : "UNKNOWN"),
            Joined.with(Serdes.String(), Serdes.String(), Serdes.String())
        );

        // 3. KStream-GlobalKTable foreign-key join (impressions keyed by userId, catalog keyed by campaignId)
        enrichedImpressions
            .join(
                campaignCatalog,
                (userId, enrichedValue) -> extractCampaignId(enrichedValue),
                (enrichedValue, campaignMeta) -> enrichedValue + "|campaign=" + campaignMeta
            )
            .to("enriched-impressions", Produced.with(Serdes.String(), Serdes.String()));

        // 4. KTable-KTable materialized changelog join (updates on either table recompute output)
        KTable<String, String> unifiedCustomerView = userProfiles.leftJoin(
            userLoyalty,
            (profile, loyalty) -> profile + "|tier=" + (loyalty != null ? loyalty : "STANDARD"),
            Materialized.as("unified-customer-store")
        );
        unifiedCustomerView
            .toStream()
            .to("unified-customers", Produced.with(Serdes.String(), Serdes.String()));

        return builder.build();
    }

    private static String extractCampaignId(String value) {
        for (String part : value.split("\\|")) {
            if (part.startsWith("campaignId=")) {
                return part.substring("campaignId=".length());
            }
        }
        return "DEFAULT";
    }
}
```

---

## 7. Time Semantics

Time in stream processing has three distinct definitions:
1. **Event Time**: When the event originally occurred at the source (embedded in the record metadata timestamp `CreateTime` or inside the payload).
2. **Ingestion Time**: When the Kafka broker appended the record to the partition log (`LogAppendTime`, configured via broker/topic `message.timestamp.type=LogAppendTime`).
3. **Processing Time**: The local wall-clock time of the Kafka Streams instance when the record is processed.

### TimestampExtractor

Kafka Streams extracts a millisecond timestamp for every incoming record via `TimestampExtractor` before routing it to downstream processors:

- `FailOnInvalidTimestamp` (default): Reads `record.timestamp()`. Throws a `StreamsException` (halting the stream thread unless caught) if the timestamp is negative (`< 0`).
- `LogAndSkipOnInvalidTimestamp`: Logs a warning and drops records with negative timestamps.
- `UsePartitionTimeOnInvalidTimestamp`: Falls back to the highest timestamp seen so far on that partition if `record.timestamp() < 0`.
- `WallclockTimestampExtractor`: Ignores the record's embedded timestamp and returns `System.currentTimeMillis()`, converting the topology to **processing-time** semantics.

When event timestamps live inside the JSON/Avro payload rather than Kafka's header timestamp, implement a custom `TimestampExtractor`.

### Stream Time and Implicit Watermarks

Unlike Apache Flink, which injects explicit `Watermark(t)` markers into data streams, Kafka Streams advances **stream time** implicitly as records flow through each `StreamTask`:
- Each input partition tracks its own `partitionTime = max(extractedTimestamp)` observed so far.
- A task's `streamTime` starts at `-1` and monotonically advances to the maximum extracted timestamp observed across processed records (and only increases, never moves backward).
- Whenever `streamTime` advances, Kafka Streams knows whether open windows have passed `windowEnd + gracePeriod` and drops older late records accordingly.
- When a task consumes multiple input partitions (e.g., a join), one partition might lag behind another in wall time while containing older event timestamps. Configure `max.task.idle.ms` (default `0`, recommended `1000`–`5000` for event-time joins) so Kafka Streams pauses processing on the fast partition briefly to fetch buffered records from the lagging partition, keeping event time synchronized across inputs.

```java
package com.example.streams.time;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.streams.processor.TimestampExtractor;

import java.nio.charset.StandardCharsets;
import java.time.Instant;

public class PayloadEventTimeExtractor implements TimestampExtractor {

    private static final ObjectMapper MAPPER = new ObjectMapper();

    @Override
    public long extract(ConsumerRecord<Object, Object> record, long partitionTime) {
        Object value = record.value();
        if (value instanceof byte[] bytes) {
            try {
                JsonNode node = MAPPER.readTree(new String(bytes, StandardCharsets.UTF_8));
                if (node.hasNonNull("eventTime")) {
                    return Instant.parse(node.get("eventTime").asText()).toEpochMilli();
                }
            } catch (Exception ignored) {
                // Fall back to Kafka record timestamp if payload lacks valid ISO-8601 eventTime
            }
        }
        long recordTs = record.timestamp();
        return recordTs >= 0 ? recordTs : partitionTime;
    }
}
```

---

## 8. Exactly-Once Semantics in Kafka Streams

Under the default `processing.guarantee=at_least_once`, a crash between flushing output/changelog records and committing consumer offsets causes replayed input records to re-execute, potentially producing duplicate outputs and double-counted aggregations.

Enabling **Exactly-Once Semantics (EOS)** sets:

```java
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
```

### How `exactly_once_v2` Works Internally

1. **Idempotent + Transactional Producer**: Kafka Streams configures the internal producer with `enable.idempotence=true`, `acks=all`, and a unique `transactional.id` (`<application.id>-<processId>-StreamThread-<threadIndex>`).
2. **Atomic Commit Cycle**: For every commit interval (`commit.interval.ms`, automatically lowered from `30000` ms to `100` ms when EOS is enabled to keep transactional commit latency small):
   - All output records produced to sink topics,
   - All state store changelog records produced to `-changelog` topics, and
   - All consumed input partition offsets (committed via `producer.sendOffsetsToTransaction(offsets, consumerGroupMetadata)`)
   are committed inside **one atomic Kafka transaction**.
3. **Read-Committed Isolation**: Downstream consumers and Kafka Streams source consumers automatically run with `isolation.level=read_committed`, meaning aborted or in-flight uncommitted transactional records in sink and changelog topics are skipped until the transaction commits.
4. **Zombie Fencing**: If a stalled instance resumes after losing its group membership, its producer epoch or consumer generation (`ConsumerGroupMetadata`, introduced in KIP-447 for brokers 2.5+) causes the transaction coordinator to reject stale writes with `ProducerFencedException` / `InvalidProducerEpochException`.

### `exactly_once_v2` vs. Legacy `exactly_once` (v1)

| Aspect | `exactly_once` (v1, deprecated in 3.0 / removed in 4.0) | `exactly_once_v2` (since 2.6+) |
| :--- | :--- | :--- |
| **Transactional producer granularity** | One `KafkaProducer` per **StreamTask** (partition) | One `KafkaProducer` per **StreamThread** |
| **Broker version requirement** | Kafka 0.11+ | Kafka 2.5+ (KIP-447 group-metadata fencing) |
| **Resource footprint (100 partitions, 4 threads)** | 100 producers, 100 coordinator transactions, 100 TCP connections per app | 4 producers, 4 active transactions, 4 TCP connections |
| **Failover & rebalance speed** | Slow (must re-init transactional producers per task) | Fast (thread-level producer persists across task rebalances) |

Important caveat: EOS in Kafka Streams guarantees exactly-once processing **within the Kafka boundary** (Kafka input -> RocksDB state -> Kafka output). Calling external databases or HTTP APIs inside `mapValues` or `peek` breaks EOS because Kafka transactions cannot roll back external HTTP side effects. Use Kafka Connect sinks or transactional outbox patterns when bridging to external systems.

---

## 9. Spring for Apache Kafka

While Kafka Streams excels at continuous Kafka-to-Kafka topology processing, enterprise Spring Boot microservices frequently need imperative producers, annotation-driven consumers with custom business logic, manual offset acknowledgment, and dead-letter error handling. **Spring for Apache Kafka** (`org.springframework.kafka:spring-kafka`, pulled in via `spring-boot-starter` alongside `spring-kafka`) provides this integration.

### Core Components

- **`KafkaAutoConfiguration` & `@EnableKafka`**: Spring Boot auto-configures `KafkaTemplate`, `ProducerFactory`, `ConsumerFactory`, `ConcurrentKafkaListenerContainerFactory`, and `KafkaAdmin` from `spring.kafka.*` properties in `application.yml`. Adding `@EnableKafka` explicitly enables `@KafkaListener` annotation processing (auto-configured when `spring-kafka` is on the classpath, and good practice on explicit `@Configuration` classes).
- **`KafkaTemplate<K, V>`**: High-level, thread-safe wrapper over `KafkaProducer` providing `send(topic, key, data)` returning `CompletableFuture<SendResult<K, V>>` in Spring Kafka 3.x (Spring Boot 3.x). Supports non-blocking async callbacks (`whenComplete`) as well as transactional execution (`executeInTransaction`).
- **`@KafkaListener(topics = "...", groupId = "...", containerFactory = "...")`**: Marks a POJO method as a Kafka message handler. Each container manages consumer polling loops across configured partitions while deserializing keys, values, and headers (`@Header(KafkaHeaders.RECEIVED_PARTITION)`, `@Payload`, `ConsumerRecord`, `Acknowledgment`).
- **`ConcurrentKafkaListenerContainerFactory<K, V>`**: Factory creating `ConcurrentMessageListenerContainer` instances. Controls `concurrency` (number of consumer threads in this app instance, capped usefully at the topic's partition count), `AckMode` (`BATCH`, `RECORD`, `MANUAL`, `MANUAL_IMMEDIATE`), batch vs single-record listeners, and the `CommonErrorHandler`.
- **`DefaultErrorHandler` with `FixedBackOff` & `DeadLetterPublishingRecoverer`**:
  - When a `@KafkaListener` throws an exception, `DefaultErrorHandler` intercepts it instead of crashing the listener container.
  - Using `new FixedBackOff(1000L, 3L)` (1-second interval, up to 3 retry attempts = 4 total executions), the error handler seeks the failing partition back to the failed offset without committing, re-delivering the record until it succeeds or exhausts retries. (Ensure `max.poll.interval.ms` exceeds total backoff duration to avoid unwanted consumer group rebalances!)
  - Once retries are exhausted, `DeadLetterPublishingRecoverer(kafkaTemplate)` publishes the poison-pill record to `<original-topic>.DLT` (same partition by default when partition counts match, or customizable via `BiFunction<ConsumerRecord<?, ?>, Exception, TopicPartition>`) enriched with diagnostic headers (`kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message`, `kafka_dlt-exception-stacktrace`, `kafka_dlt-original-topic`, `kafka_dlt-original-offset`), and `DefaultErrorHandler` commits the offset so consumption proceeds smoothly.
  - Non-transient exceptions (e.g., `IllegalArgumentException`, `DeserializationException`) should be registered via `errorHandler.addNotRetryableExceptions(...)` so they route immediately to the DLT without wasting retry cycles.
- **`KafkaAdmin`**: Automatically inspects all `NewTopic` beans (`TopicBuilder.name(...).partitions(...).replicas(...).build()`) on application startup and creates missing topics (or increases partition counts) against the cluster.

---

## 10. Full Spring Boot Kafka Application

Below is a complete, runnable Spring Boot 3.x + Spring Kafka 3.x application including Maven `pom.xml`, `application.yml`, domain model, `KafkaAdmin` topic declarations, `KafkaTemplate` producer with `CompletableFuture` handling, and `@KafkaListener` consumer with `MANUAL_IMMEDIATE` acknowledgment, `DefaultErrorHandler`, `FixedBackOff`, `DeadLetterPublishingRecoverer`, and a DLT handler.

### `pom.xml`

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>order-kafka-service</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

### `src/main/resources/application.yml`

```yaml
server:
  port: 8080

spring:
  application:
    name: order-kafka-service
  kafka:
    bootstrap-servers: localhost:9092
    admin:
      fail-fast: true
      properties:
        request.timeout.ms: 10000
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
      retries: 2147483647
      properties:
        enable.idempotence: true
        linger.ms: 10
        batch.size: 32768
        compression.type: lz4
        spring.json.add.type.headers: false
    consumer:
      group-id: order-processing-group
      auto-offset-reset: earliest
      enable-auto-commit: false
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.value.default.type: com.example.orders.model.OrderEvent
        spring.json.trusted.packages: com.example.orders.model
        max.poll.records: 100
        max.poll.interval.ms: 300000
    listener:
      ack-mode: manual_immediate
      concurrency: 3
```

### Domain Model, Topic Config, Producer, Error Handler, and Consumer

```java
// src/main/java/com/example/orders/model/OrderEvent.java
package com.example.orders.model;

import java.math.BigDecimal;
import java.time.Instant;

public record OrderEvent(
    String orderId,
    String customerId,
    BigDecimal amount,
    String currency,
    Instant createdAt
) {}
```

```java
// src/main/java/com/example/orders/config/KafkaTopicConfig.java
package com.example.orders.config;

import org.apache.kafka.clients.admin.AdminClientConfig;
import org.apache.kafka.clients.admin.NewTopic;
import org.apache.kafka.common.config.TopicConfig;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.kafka.core.KafkaAdmin;

import java.util.Map;

@Configuration
public class KafkaTopicConfig {

    public static final String ORDERS_TOPIC = "orders";
    public static final String ORDERS_DLT_TOPIC = "orders.DLT";

    @Bean
    public KafkaAdmin kafkaAdmin(@Value("${spring.kafka.bootstrap-servers}") String bootstrapServers) {
        return new KafkaAdmin(Map.of(
            AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers
        ));
    }

    @Bean
    public NewTopic ordersTopic() {
        return TopicBuilder.name(ORDERS_TOPIC)
            .partitions(6)
            .replicas(1)
            .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(7L * 24 * 60 * 60 * 1000))
            .config(TopicConfig.COMPRESSION_TYPE_CONFIG, "lz4")
            .build();
    }

    @Bean
    public NewTopic ordersDltTopic() {
        return TopicBuilder.name(ORDERS_DLT_TOPIC)
            .partitions(6)
            .replicas(1)
            .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(30L * 24 * 60 * 60 * 1000))
            .build();
    }
}
```

```java
// src/main/java/com/example/orders/config/KafkaProducerConfig.java
package com.example.orders.config;

import com.example.orders.model.OrderEvent;
import org.springframework.boot.autoconfigure.kafka.KafkaProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.core.DefaultKafkaProducerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.core.ProducerFactory;

@Configuration
public class KafkaProducerConfig {

    @Bean
    public ProducerFactory<String, OrderEvent> orderProducerFactory(KafkaProperties kafkaProperties) {
        return new DefaultKafkaProducerFactory<>(kafkaProperties.buildProducerProperties(null));
    }

    @Bean
    public KafkaTemplate<String, OrderEvent> orderKafkaTemplate(
        ProducerFactory<String, OrderEvent> orderProducerFactory
    ) {
        return new KafkaTemplate<>(orderProducerFactory);
    }
}
```

```java
// src/main/java/com/example/orders/service/OrderProducerService.java
package com.example.orders.service;

import com.example.orders.config.KafkaTopicConfig;
import com.example.orders.model.OrderEvent;
import org.apache.kafka.clients.producer.RecordMetadata;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.SendResult;
import org.springframework.stereotype.Service;

import java.util.concurrent.CompletableFuture;

@Service
public class OrderProducerService {

    private static final Logger LOG = LoggerFactory.getLogger(OrderProducerService.class);

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public OrderProducerService(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public CompletableFuture<SendResult<String, OrderEvent>> publishOrder(OrderEvent event) {
        return kafkaTemplate
            .send(KafkaTopicConfig.ORDERS_TOPIC, event.customerId(), event)
            .whenComplete((result, ex) -> {
                if (ex != null) {
                    LOG.error("Failed to publish orderId={} to Kafka", event.orderId(), ex);
                    return;
                }
                RecordMetadata meta = result.getRecordMetadata();
                LOG.info(
                    "Published orderId={} topic={} partition={} offset={}",
                    event.orderId(), meta.topic(), meta.partition(), meta.offset()
                );
            });
    }
}
```

```java
// src/main/java/com/example/orders/config/KafkaConsumerConfig.java
package com.example.orders.config;

import com.example.orders.model.OrderEvent;
import org.apache.kafka.common.TopicPartition;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.autoconfigure.kafka.KafkaProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.annotation.EnableKafka;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.ContainerProperties;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.kafka.support.serializer.DeserializationException;
import org.springframework.util.backoff.FixedBackOff;

@EnableKafka
@Configuration
public class KafkaConsumerConfig {

    private static final Logger LOG = LoggerFactory.getLogger(KafkaConsumerConfig.class);

    @Bean
    public ConsumerFactory<String, OrderEvent> orderConsumerFactory(KafkaProperties kafkaProperties) {
        return new DefaultKafkaConsumerFactory<>(kafkaProperties.buildConsumerProperties(null));
    }

    @Bean
    public DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<String, OrderEvent> orderKafkaTemplate) {
        DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
            orderKafkaTemplate,
            (record, ex) -> {
                LOG.error(
                    "Routing record key={} from topic={} partition={} offset={} to DLT due to {}",
                    record.key(), record.topic(), record.partition(), record.offset(), ex.getMessage()
                );
                return new TopicPartition(record.topic() + ".DLT", record.partition());
            }
        );

        // Retry 3 times with 1000ms fixed interval before sending to DLT
        DefaultErrorHandler errorHandler = new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3L));
        errorHandler.addNotRetryableExceptions(IllegalArgumentException.class, DeserializationException.class);
        errorHandler.setCommitRecovered(true);
        return errorHandler;
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, OrderEvent> orderListenerContainerFactory(
        ConsumerFactory<String, OrderEvent> orderConsumerFactory,
        DefaultErrorHandler kafkaErrorHandler
    ) {
        ConcurrentKafkaListenerContainerFactory<String, OrderEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();
        factory.setConsumerFactory(orderConsumerFactory);
        factory.setConcurrency(3);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
        factory.setCommonErrorHandler(kafkaErrorHandler);
        return factory;
    }
}
```

```java
// src/main/java/com/example/orders/service/OrderConsumerService.java
package com.example.orders.service;

import com.example.orders.config.KafkaTopicConfig;
import com.example.orders.model.OrderEvent;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.Acknowledgment;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;

@Service
public class OrderConsumerService {

    private static final Logger LOG = LoggerFactory.getLogger(OrderConsumerService.class);

    @KafkaListener(
        topics = KafkaTopicConfig.ORDERS_TOPIC,
        groupId = "order-processing-group",
        containerFactory = "orderListenerContainerFactory"
    )
    public void onOrderEvent(
        ConsumerRecord<String, OrderEvent> record,
        Acknowledgment acknowledgment
    ) {
        OrderEvent event = record.value();
        if (event == null || event.amount() == null || event.amount().compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Invalid order payload or non-positive amount: " + event);
        }

        LOG.info(
            "Processed orderId={} customerId={} amount={} partition={} offset={}",
            event.orderId(), event.customerId(), event.amount(), record.partition(), record.offset()
        );

        // Commit offset immediately only after downstream business work succeeds
        acknowledgment.acknowledge();
    }

    @KafkaListener(
        topics = KafkaTopicConfig.ORDERS_DLT_TOPIC,
        groupId = "order-dlt-group"
    )
    public void onDeadLetter(
        ConsumerRecord<String, OrderEvent> record,
        @Header(name = KafkaHeaders.DLT_EXCEPTION_MESSAGE, required = false) String exceptionMessage,
        Acknowledgment acknowledgment
    ) {
        LOG.warn(
            "Consumed DLT record key={} offset={} reason={}",
            record.key(), record.offset(), exceptionMessage
        );
        acknowledgment.acknowledge();
    }
}
```

```java
// src/main/java/com/example/orders/OrderApplication.java
package com.example.orders;

import com.example.orders.model.OrderEvent;
import com.example.orders.service.OrderProducerService;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Instant;
import java.util.Map;
import java.util.UUID;

@SpringBootApplication
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }

    @RestController
    @RequestMapping("/api/orders")
    public static class OrderController {
        private final OrderProducerService producerService;

        public OrderController(OrderProducerService producerService) {
            this.producerService = producerService;
        }

        @PostMapping
        public Map<String, String> submitOrder(@RequestBody OrderEvent request) {
            OrderEvent event = new OrderEvent(
                request.orderId() != null ? request.orderId() : UUID.randomUUID().toString(),
                request.customerId(),
                request.amount(),
                request.currency(),
                request.createdAt() != null ? request.createdAt() : Instant.now()
            );
            producerService.publishOrder(event);
            return Map.of("status", "ACCEPTED", "orderId", event.orderId());
        }
    }
}
```

---

## 11. Full Kafka Streams Application

Below is a complete, runnable Kafka Streams suite covering four core production patterns:
1. **Word Count Topology** (`KStream -> flatMapValues -> groupBy -> count -> toStream -> to`)
2. **Windowed Order Aggregation Topology** (5-minute tumbling sum of order amounts per customer)
3. **KStream-KTable Enrichment Join** (enriching `OrderEvent` with `CustomerProfile` reference state)
4. **Interactive Query REST Endpoint** (querying local RocksDB `KeyValueStore` and routing requests across instances via `StreamsMetadata` and `HostInfo`)

### Shared Jackson JSON Serde and Domain Records

```java
// src/main/java/com/example/streams/serde/JsonSerde.java
package com.example.streams.serde;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import org.apache.kafka.common.errors.SerializationException;
import org.apache.kafka.common.serialization.Deserializer;
import org.apache.kafka.common.serialization.Serde;
import org.apache.kafka.common.serialization.Serializer;

import java.nio.charset.StandardCharsets;

public class JsonSerde<T> implements Serde<T> {

    private static final ObjectMapper MAPPER = new ObjectMapper().registerModule(new JavaTimeModule());
    private final Class<T> targetType;

    public JsonSerde(Class<T> targetType) {
        this.targetType = targetType;
    }

    @Override
    public Serializer<T> serializer() {
        return (topic, data) -> {
            if (data == null) {
                return null;
            }
            try {
                return MAPPER.writeValueAsString(data).getBytes(StandardCharsets.UTF_8);
            } catch (Exception ex) {
                throw new SerializationException("Error serializing JSON for " + targetType.getSimpleName(), ex);
            }
        };
    }

    @Override
    public Deserializer<T> deserializer() {
        return (topic, bytes) -> {
            if (bytes == null || bytes.length == 0) {
                return null;
            }
            try {
                return MAPPER.readValue(bytes, targetType);
            } catch (Exception ex) {
                throw new SerializationException("Error deserializing JSON for " + targetType.getSimpleName(), ex);
            }
        };
    }
}
```

```java
// src/main/java/com/example/streams/model/StreamModels.java
package com.example.streams.model;

public final class StreamModels {
    private StreamModels() {}

    public record OrderEvent(String orderId, String customerId, double amount, long timestampMs) {}
    public record CustomerProfile(String customerId, String fullName, String tier) {}
    public record EnrichedOrder(String orderId, String customerId, String customerName, String tier, double amount) {}
    public record CustomerWindowTotal(String customerId, long windowStartMs, long windowEndMs, double totalAmount) {}
}
```

### Complete Topologies (Word Count, Windowed Order Sum, KStream-KTable Join)

```java
// src/main/java/com/example/streams/topology/OrderAnalyticsTopology.java
package com.example.streams.topology;

import com.example.streams.model.StreamModels.CustomerProfile;
import com.example.streams.model.StreamModels.CustomerWindowTotal;
import com.example.streams.model.StreamModels.EnrichedOrder;
import com.example.streams.model.StreamModels.OrderEvent;
import com.example.streams.serde.JsonSerde;
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.common.utils.Bytes;
import org.apache.kafka.streams.KeyValue;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Grouped;
import org.apache.kafka.streams.kstream.Joined;
import org.apache.kafka.streams.kstream.KStream;
import org.apache.kafka.streams.kstream.KTable;
import org.apache.kafka.streams.kstream.Materialized;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.kstream.TimeWindows;
import org.apache.kafka.streams.state.KeyValueStore;
import org.apache.kafka.streams.state.WindowStore;

import java.time.Duration;
import java.util.Arrays;
import java.util.Locale;

public class OrderAnalyticsTopology {

    public static final String WORD_COUNTS_STORE = "word-counts-store";
    public static final String CUSTOMER_TOTALS_5M_STORE = "customer-order-totals-5m-store";
    public static final String CUSTOMER_LIFETIME_STORE = "customer-lifetime-spend-store";

    public static Topology buildWordCountTopology() {
        StreamsBuilder builder = new StreamsBuilder();
        KStream<String, String> textLines = builder.stream(
            "text-lines",
            Consumed.with(Serdes.String(), Serdes.String())
        );

        textLines
            .flatMapValues(line -> Arrays.asList(line.toLowerCase(Locale.ROOT).split("\\W+")))
            .filter((key, word) -> word != null && !word.isBlank())
            .groupBy((ignoredKey, word) -> word, Grouped.with(Serdes.String(), Serdes.String()))
            .count(Materialized.<String, Long, KeyValueStore<Bytes, byte[]>>as(WORD_COUNTS_STORE)
                .withKeySerde(Serdes.String())
                .withValueSerde(Serdes.Long()))
            .toStream()
            .to("word-counts", Produced.with(Serdes.String(), Serdes.Long()));

        return builder.build();
    }

    public static Topology buildOrderTopology() {
        StreamsBuilder builder = new StreamsBuilder();

        JsonSerde<OrderEvent> orderSerde = new JsonSerde<>(OrderEvent.class);
        JsonSerde<CustomerProfile> profileSerde = new JsonSerde<>(CustomerProfile.class);
        JsonSerde<EnrichedOrder> enrichedSerde = new JsonSerde<>(EnrichedOrder.class);
        JsonSerde<CustomerWindowTotal> windowTotalSerde = new JsonSerde<>(CustomerWindowTotal.class);

        KStream<String, OrderEvent> orders = builder.stream(
            "orders-events",
            Consumed.with(Serdes.String(), orderSerde)
        );

        KTable<String, CustomerProfile> customers = builder.table(
            "customers-ref",
            Consumed.with(Serdes.String(), profileSerde),
            Materialized.<String, CustomerProfile, KeyValueStore<Bytes, byte[]>>as("customers-ref-store")
                .withKeySerde(Serdes.String())
                .withValueSerde(profileSerde)
        );

        // 1. KStream-KTable Join: enrich incoming orders with customer tier and name
        orders
            .leftJoin(
                customers,
                (order, profile) -> new EnrichedOrder(
                    order.orderId(),
                    order.customerId(),
                    profile != null ? profile.fullName() : "GUEST",
                    profile != null ? profile.tier() : "BASIC",
                    order.amount()
                ),
                Joined.with(Serdes.String(), orderSerde, profileSerde)
            )
            .to("orders-enriched", Produced.with(Serdes.String(), enrichedSerde));

        // 2. Windowed Order Aggregation: 5-minute tumbling sum per customer with 1-minute grace
        orders
            .groupByKey(Grouped.with(Serdes.String(), orderSerde))
            .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)))
            .aggregate(
                () -> 0.0,
                (customerId, order, currentSum) -> currentSum + order.amount(),
                Materialized.<String, Double, WindowStore<Bytes, byte[]>>as(CUSTOMER_TOTALS_5M_STORE)
                    .withKeySerde(Serdes.String())
                    .withValueSerde(Serdes.Double())
                    .withRetention(Duration.ofHours(1))
            )
            .toStream()
            .map((windowedKey, sum) -> KeyValue.pair(
                windowedKey.key(),
                new CustomerWindowTotal(
                    windowedKey.key(),
                    windowedKey.window().start(),
                    windowedKey.window().end(),
                    sum
                )
            ))
            .to("customer-order-totals-5m", Produced.with(Serdes.String(), windowTotalSerde));

        // 3. Non-windowed lifetime spend store exposed for Interactive Queries
        orders
            .groupByKey(Grouped.with(Serdes.String(), orderSerde))
            .aggregate(
                () -> 0.0,
                (customerId, order, total) -> total + order.amount(),
                Materialized.<String, Double, KeyValueStore<Bytes, byte[]>>as(CUSTOMER_LIFETIME_STORE)
                    .withKeySerde(Serdes.String())
                    .withValueSerde(Serdes.Double())
            );

        return builder.build();
    }
}
```

### Interactive Query HTTP Endpoint and Application Runner

```java
// src/main/java/com/example/streams/iq/InteractiveQueryServer.java
package com.example.streams.iq;

import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import org.apache.kafka.common.serialization.StringSerializer;
import org.apache.kafka.streams.KafkaStreams;
import org.apache.kafka.streams.KeyQueryMetadata;
import org.apache.kafka.streams.StoreQueryParameters;
import org.apache.kafka.streams.state.HostInfo;
import org.apache.kafka.streams.state.QueryableStoreTypes;
import org.apache.kafka.streams.state.ReadOnlyKeyValueStore;

import java.io.IOException;
import java.io.OutputStream;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.util.concurrent.Executors;

public class InteractiveQueryServer {

    private final KafkaStreams streams;
    private final HostInfo selfHostInfo;
    private final String storeName;
    private final HttpClient httpClient = HttpClient.newHttpClient();
    private HttpServer server;

    public InteractiveQueryServer(KafkaStreams streams, HostInfo selfHostInfo, String storeName) {
        this.streams = streams;
        this.selfHostInfo = selfHostInfo;
        this.storeName = storeName;
    }

    public void start() throws IOException {
        server = HttpServer.create(new InetSocketAddress(selfHostInfo.port()), 0);
        server.createContext("/customers/", this::handleGetCustomerSpend);
        server.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        server.start();
    }

    public void stop() {
        if (server != null) {
            server.stop(2);
        }
    }

    private void handleGetCustomerSpend(HttpExchange exchange) throws IOException {
        if (!"GET".equalsIgnoreCase(exchange.getRequestMethod())) {
            writeResponse(exchange, 405, "{\"error\":\"Method Not Allowed\"}");
            return;
        }

        String path = exchange.getRequestURI().getPath();
        String customerId = path.substring("/customers/".length());
        if (customerId.isBlank()) {
            writeResponse(exchange, 400, "{\"error\":\"Customer ID required\"}");
            return;
        }

        KeyQueryMetadata metadata = streams.queryMetadataForKey(
            storeName, customerId, new StringSerializer()
        );
        if (metadata == null || metadata.equals(KeyQueryMetadata.NOT_AVAILABLE)) {
            writeResponse(exchange, 503, "{\"error\":\"Metadata temporarily unavailable during rebalance\"}");
            return;
        }

        HostInfo owner = metadata.activeHost();
        if (!owner.equals(selfHostInfo)) {
            // Forward request to the peer instance owning this key's partition
            try {
                String remoteUrl = String.format("http://%s:%d/customers/%s", owner.host(), owner.port(), customerId);
                HttpRequest req = HttpRequest.newBuilder(URI.create(remoteUrl)).GET().build();
                HttpResponse<String> resp = httpClient.send(req, HttpResponse.BodyHandlers.ofString());
                writeResponse(exchange, resp.statusCode(), resp.body());
            } catch (Exception ex) {
                writeResponse(exchange, 502, "{\"error\":\"Peer lookup failed: " + ex.getMessage() + "\"}");
            }
            return;
        }

        ReadOnlyKeyValueStore<String, Double> store = streams.store(
            StoreQueryParameters.fromNameAndType(storeName, QueryableStoreTypes.keyValueStore())
        );
        Double spend = store.get(customerId);
        if (spend == null) {
            writeResponse(exchange, 404, "{\"error\":\"Customer not found\"}");
            return;
        }

        String json = String.format("{\"customerId\":\"%s\",\"lifetimeSpend\":%.2f}", customerId, spend);
        writeResponse(exchange, 200, json);
    }

    private static void writeResponse(HttpExchange exchange, int status, String body) throws IOException {
        byte[] bytes = body.getBytes(StandardCharsets.UTF_8);
        exchange.getResponseHeaders().set("Content-Type", "application/json");
        exchange.sendResponseHeaders(status, bytes.length);
        try (OutputStream out = exchange.getResponseBody()) {
            out.write(bytes);
        }
    }
}
```

```java
// src/main/java/com/example/streams/OrderAnalyticsApp.java
package com.example.streams;

import com.example.streams.iq.InteractiveQueryServer;
import com.example.streams.state.BoundedRocksDBConfigSetter;
import com.example.streams.topology.OrderAnalyticsTopology;
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.KafkaStreams;
import org.apache.kafka.streams.StreamsConfig;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.state.HostInfo;

import java.io.IOException;
import java.util.Properties;
import java.util.concurrent.CountDownLatch;

public class OrderAnalyticsApp {

    public static void main(String[] args) throws IOException, InterruptedException {
        String host = System.getProperty("app.host", "localhost");
        int port = Integer.parseInt(System.getProperty("app.port", "7070"));

        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "order-analytics-v1");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(StreamsConfig.DEFAULT_KEY_SERDE_CLASS_CONFIG, Serdes.StringSerde.class.getName());
        props.put(StreamsConfig.DEFAULT_VALUE_SERDE_CLASS_CONFIG, Serdes.StringSerde.class.getName());
        props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
        props.put(StreamsConfig.NUM_STREAM_THREADS_CONFIG, 2);
        props.put(StreamsConfig.NUM_STANDBY_REPLICAS_CONFIG, 1);
        props.put(StreamsConfig.STATESTORE_CACHE_MAX_BYTES_CONFIG, 10 * 1024 * 1024L);
        props.put(StreamsConfig.APPLICATION_SERVER_CONFIG, host + ":" + port);
        props.put(StreamsConfig.ROCKSDB_CONFIG_SETTER_CLASS_CONFIG, BoundedRocksDBConfigSetter.class.getName());

        Topology topology = OrderAnalyticsTopology.buildOrderTopology();
        KafkaStreams streams = new KafkaStreams(topology, props);
        InteractiveQueryServer iqServer = new InteractiveQueryServer(
            streams, new HostInfo(host, port), OrderAnalyticsTopology.CUSTOMER_LIFETIME_STORE
        );

        CountDownLatch shutdownLatch = new CountDownLatch(1);
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            iqServer.stop();
            streams.close();
            shutdownLatch.countDown();
        }));

        streams.start();
        iqServer.start();
        shutdownLatch.await();
    }
}
```

---

## 12. Testing Kafka Streams with TopologyTestDriver

`TopologyTestDriver` (from `org.apache.kafka:kafka-streams-test-utils`) executes your complete Kafka Streams topology synchronously inside a unit test JVM—with **zero** Kafka brokers, **zero** ZooKeeper/KRaft processes, and **zero** network polling delays.

### How TopologyTestDriver Works

- `TestInputTopic<K, V>`: created via `driver.createInputTopic(topicName, keySerializer, valueSerializer)`. Injects records with deterministic timestamps via `pipeInput(key, value, instant)`.
- `TestOutputTopic<K, V>`: created via `driver.createOutputTopic(topicName, keyDeserializer, valueDeserializer)`. Drains emitted records via `readKeyValue()`, `readRecord()`, or `readKeyValuesToMap()`.
- Direct state store assertions: `driver.getKeyValueStore(name)` and `driver.getWindowStore(name)` inspect intermediate state without needing an external consumer.
- **Avro Testing**: combine `TopologyTestDriver` with Confluent's `MockSchemaRegistryClient` and `SpecificAvroSerde` / `GenericAvroSerde` (registering `mock://test-registry` as `schema.registry.url`) to validate schema evolution and serialization contracts in milliseconds.

```java
// src/test/java/com/example/streams/OrderAnalyticsTopologyTest.java
package com.example.streams;

import com.example.streams.model.StreamModels.CustomerProfile;
import com.example.streams.model.StreamModels.CustomerWindowTotal;
import com.example.streams.model.StreamModels.EnrichedOrder;
import com.example.streams.model.StreamModels.OrderEvent;
import com.example.streams.serde.JsonSerde;
import com.example.streams.topology.OrderAnalyticsTopology;
import io.confluent.kafka.schemaregistry.client.MockSchemaRegistryClient;
import io.confluent.kafka.serializers.AbstractKafkaSchemaSerDeConfig;
import io.confluent.kafka.streams.serdes.avro.GenericAvroSerde;
import org.apache.avro.Schema;
import org.apache.avro.generic.GenericData;
import org.apache.avro.generic.GenericRecord;
import org.apache.kafka.common.serialization.Serdes;
import org.apache.kafka.streams.StreamsBuilder;
import org.apache.kafka.streams.StreamsConfig;
import org.apache.kafka.streams.TestInputTopic;
import org.apache.kafka.streams.TestOutputTopic;
import org.apache.kafka.streams.Topology;
import org.apache.kafka.streams.TopologyTestDriver;
import org.apache.kafka.streams.kstream.Consumed;
import org.apache.kafka.streams.kstream.Produced;
import org.apache.kafka.streams.state.KeyValueStore;
import org.apache.kafka.streams.test.TestRecord;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.Properties;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertFalse;

class OrderAnalyticsTopologyTest {

    private TopologyTestDriver testDriver;
    private TestInputTopic<String, OrderEvent> ordersInput;
    private TestInputTopic<String, CustomerProfile> customersInput;
    private TestOutputTopic<String, EnrichedOrder> enrichedOutput;
    private TestOutputTopic<String, CustomerWindowTotal> windowTotalsOutput;

    @BeforeEach
    void setUp() {
        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "order-analytics-test");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "dummy:9092");
        props.put(StreamsConfig.STATESTORE_CACHE_MAX_BYTES_CONFIG, 0L);

        Topology topology = OrderAnalyticsTopology.buildOrderTopology();
        testDriver = new TopologyTestDriver(topology, props);

        JsonSerde<OrderEvent> orderSerde = new JsonSerde<>(OrderEvent.class);
        JsonSerde<CustomerProfile> profileSerde = new JsonSerde<>(CustomerProfile.class);
        JsonSerde<EnrichedOrder> enrichedSerde = new JsonSerde<>(EnrichedOrder.class);
        JsonSerde<CustomerWindowTotal> windowTotalSerde = new JsonSerde<>(CustomerWindowTotal.class);

        ordersInput = testDriver.createInputTopic(
            "orders-events", Serdes.String().serializer(), orderSerde.serializer()
        );
        customersInput = testDriver.createInputTopic(
            "customers-ref", Serdes.String().serializer(), profileSerde.serializer()
        );
        enrichedOutput = testDriver.createOutputTopic(
            "orders-enriched", Serdes.String().deserializer(), enrichedSerde.deserializer()
        );
        windowTotalsOutput = testDriver.createOutputTopic(
            "customer-order-totals-5m", Serdes.String().deserializer(), windowTotalSerde.deserializer()
        );
    }

    @AfterEach
    void tearDown() {
        testDriver.close();
    }

    @Test
    void shouldEnrichOrdersAndAggregateTumblingWindowsWithGracePeriod() {
        Instant t0 = Instant.parse("2026-01-10T10:01:00Z");
        Instant t1 = Instant.parse("2026-01-10T10:03:00Z");
        Instant t2AdvanceStreamTime = Instant.parse("2026-01-10T10:05:30Z");
        Instant tLateInsideGrace = Instant.parse("2026-01-10T10:04:00Z");
        Instant tTooLateAfterGrace = Instant.parse("2026-01-10T10:07:30Z");

        customersInput.pipeInput("cust-1", new CustomerProfile("cust-1", "Alice", "GOLD"), t0);

        ordersInput.pipeInput("cust-1", new OrderEvent("ord-1", "cust-1", 40.0, t0.toEpochMilli()), t0);
        ordersInput.pipeInput("cust-1", new OrderEvent("ord-2", "cust-1", 60.0, t1.toEpochMilli()), t1);

        // Verify KStream-KTable enrichment join
        List<TestRecord<String, EnrichedOrder>> enriched = enrichedOutput.readRecordsToList();
        assertEquals(2, enriched.size());
        assertEquals("GOLD", enriched.get(0).value().tier());

        // Advance stream time to 10:05:30 (inside 1-minute grace for [10:00, 10:05) window)
        ordersInput.pipeInput("cust-2", new OrderEvent("ord-3", "cust-2", 25.0, t2AdvanceStreamTime.toEpochMilli()), t2AdvanceStreamTime);

        // Late arrival for [10:00, 10:05) still accepted because 10:05:30 - 10:05:00 <= 60s grace
        ordersInput.pipeInput("cust-1", new OrderEvent("ord-4", "cust-1", 15.0, tLateInsideGrace.toEpochMilli()), tLateInsideGrace);

        // Advance stream time past grace period (10:07:30) and attempt late event for 10:00 window
        ordersInput.pipeInput("cust-2", new OrderEvent("ord-5", "cust-2", 10.0, tTooLateAfterGrace.toEpochMilli()), tTooLateAfterGrace);
        ordersInput.pipeInput("cust-1", new OrderEvent("ord-6-dropped", "cust-1", 999.0, t1.toEpochMilli()), t1);

        List<TestRecord<String, CustomerWindowTotal>> totals = windowTotalsOutput.readRecordsToList();
        double latestCust1Window1Sum = totals.stream()
            .filter(r -> r.key().equals("cust-1"))
            .mapToDouble(r -> r.value().totalAmount())
            .max()
            .orElse(0.0);
        assertEquals(115.0, latestCust1Window1Sum, 0.001);

        // Direct state store inspection
        KeyValueStore<String, Double> lifetimeStore =
            testDriver.getKeyValueStore(OrderAnalyticsTopology.CUSTOMER_LIFETIME_STORE);
        assertEquals(1114.0, lifetimeStore.get("cust-1"), 0.001);
        List<TestRecord<String, EnrichedOrder>> remainingEnriched = enrichedOutput.readRecordsToList();
        assertEquals(4, remainingEnriched.size());
        assertEquals("GUEST", remainingEnriched.get(0).value().customerName());
    }

    @Test
    void shouldTestWordCountTopology() {
        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "word-count-test");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "dummy:9092");

        try (TopologyTestDriver wcDriver = new TopologyTestDriver(OrderAnalyticsTopology.buildWordCountTopology(), props)) {
            TestInputTopic<String, String> in = wcDriver.createInputTopic(
                "text-lines", Serdes.String().serializer(), Serdes.String().serializer()
            );
            TestOutputTopic<String, Long> out = wcDriver.createOutputTopic(
                "word-counts", Serdes.String().deserializer(), Serdes.Long().deserializer()
            );

            in.pipeInput("k1", "Kafka Streams scales Kafka");
            Map<String, Long> counts = out.readKeyValuesToMap();
            assertEquals(2L, counts.get("kafka"));
            assertEquals(1L, counts.get("streams"));
        }
    }

    @Test
    void shouldDeserializeAndProcessAvroWithMockSchemaRegistry() {
        MockSchemaRegistryClient registryClient = new MockSchemaRegistryClient();
        Map<String, String> serdeConfig = Map.of(
            AbstractKafkaSchemaSerDeConfig.SCHEMA_REGISTRY_URL_CONFIG, "mock://test-registry"
        );

        GenericAvroSerde avroSerde = new GenericAvroSerde(registryClient);
        avroSerde.configure(serdeConfig, false);

        StreamsBuilder builder = new StreamsBuilder();
        builder.stream("avro-in", Consumed.with(Serdes.String(), avroSerde))
            .filter((k, rec) -> (Integer) rec.get("amount") >= 100)
            .to("avro-out", Produced.with(Serdes.String(), avroSerde));

        Properties props = new Properties();
        props.put(StreamsConfig.APPLICATION_ID_CONFIG, "avro-test");
        props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "dummy:9092");

        Schema avroSchema = new Schema.Parser().parse(
            "{\"type\":\"record\",\"name\":\"Tx\",\"fields\":[{\"name\":\"amount\",\"type\":\"int\"}]}"
        );
        GenericRecord highTx = new GenericData.Record(avroSchema);
        highTx.put("amount", 250);
        GenericRecord lowTx = new GenericData.Record(avroSchema);
        lowTx.put("amount", 25);

        try (TopologyTestDriver avroDriver = new TopologyTestDriver(builder.build(), props)) {
            TestInputTopic<String, GenericRecord> in = avroDriver.createInputTopic(
                "avro-in", Serdes.String().serializer(), avroSerde.serializer()
            );
            TestOutputTopic<String, GenericRecord> out = avroDriver.createOutputTopic(
                "avro-out", Serdes.String().deserializer(), avroSerde.deserializer()
            );

            in.pipeInput("tx-1", lowTx);
            in.pipeInput("tx-2", highTx);

            List<TestRecord<String, GenericRecord>> results = out.readRecordsToList();
            assertEquals(1, results.size());
            assertEquals(250, results.get(0).value().get("amount"));
        }
    }
}
```

---

## 13. Kafka Streams Configuration

Properly tuning Kafka Streams requires understanding how its configuration properties affect consumer groups, internal topics, local state, and latency.

| Property | Default | Purpose and Production Guidance |
| :--- | :--- | :--- |
| `application.id` | Required | Unique app identifier. Controls: (1) Consumer `group.id`, (2) prefix for internal repartition/changelog topics (`<app.id>-<store>-changelog`), (3) subdirectory under `state.dir`, (4) `client.id` prefix. **Changing this resets all consumer offsets and detaches existing state stores.** |
| `bootstrap.servers` | Required | Comma-separated seed broker list (`host1:9092,host2:9092`). |
| `default.key.serde` | `ByteArraySerde` | Fallback key `Serde` when DSL operators omit explicit `Consumed`/`Produced`/`Grouped`/`Materialized` serdes. |
| `default.value.serde` | `ByteArraySerde` | Fallback value `Serde` for DSL operators. |
| `num.stream.threads` | `1` | Number of `StreamThread`s per JVM instance. Total active threads across all instances need not exceed the maximum input topic partition count; extra threads stay idle until tasks rebalance. |
| `statestore.cache.max.bytes` | `10485760` (10 MB) | Total in-memory record cache across the `KafkaStreams` instance (replaces deprecated `cache.max.bytes.buffering`). Reduce to `0` for lowest per-record latency; increase (e.g., `64 MB`) for higher throughput and hot-key deduplication. |
| `processing.guarantee` | `at_least_once` | Set to `exactly_once_v2` on Kafka 2.5+ clusters for atomic read-process-write semantics. |
| `num.standby.replicas` | `0` | Number of warm shadow replicas maintained per stateful task. Set to `1` in production to eliminate long changelog rebuilds on instance failure. |
| `commit.interval.ms` | `30000` (`100` under EOS) | Frequency of offset commits, record cache flushes, and RocksDB state flushes. |
| `state.dir` | `/tmp/kafka-streams` | Local filesystem path for RocksDB files. **Always point to a persistent, fast SSD volume outside `/tmp` in production**, otherwise OS tmp-cleaners or pod restarts force full changelog restores. |
| `max.task.idle.ms` | `0` | Maximum time a multi-input task waits for lagging partitions so event-time joins remain synchronized. Set to `1000`–`5000` for `KStream-KTable` or `KStream-KStream` joins. |
| `application.server` | `""` | Advertised `host:port` for Interactive Queries metadata discovery across pods. |
| `default.deserialization.exception.handler` | `LogAndFailExceptionHandler` | Switch to `LogAndContinueExceptionHandler` (or a custom DLT handler) if poison-pill messages must not crash stream threads. |
| `default.production.exception.handler` | `DefaultProductionExceptionHandler` | Handles sink serialization or broker errors (e.g., `RecordTooLargeException`). |
| `rocksdb.config.setter` | None | Custom class bounding RocksDB block cache and write buffers inside containers. |

### Production Configuration Verification Checklist

Before deploying a Kafka Streams service to production:
1. Mount `state.dir` on persistent fast local NVMe/EBS storage (or rely on `num.standby.replicas >= 1` with ephemeral volumes and configure `acceptable.recovery.lag`).
2. Configure `BoundedRocksDBConfigSetter` so `RocksDB off-heap cache + JVM Xmx + OS overhead < container memory limit`.
3. Inspect `topology.describe()` to confirm zero unexpected internal repartition topics and proper store naming via `Materialized.as(...)` (ensuring store names do not break across code refactors).
4. Set `processing.guarantee=exactly_once_v2` if duplicates are unacceptable downstream, and verify brokers run Kafka 2.5+ with `transaction.state.log.replication.factor >= 3` and `transaction.state.log.min.isr >= 2`.
5. Pre-create input and output topics explicitly with explicit partition counts and `min.insync.replicas=2`; let Kafka Streams manage only its `<application.id>-*` internal topics.
