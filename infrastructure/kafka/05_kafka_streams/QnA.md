# Kafka Streams and Spring Kafka Q&A

**Q1: What is the difference between KStream, KTable, and GlobalKTable?**

A `KStream` models an unbounded, append-only stream of independent, immutable events.
Receiving two records with the same key keeps both records in the stream, making it ideal for payments, clicks, or sensor readings.
A `KTable` models a partitioned upsert changelog stream representing the latest known value per key.
A non-null record overwrites the prior value for that key, while a `null` value (a tombstone) deletes the key from the local RocksDB state store and compacted changelog topic.
Each application instance holds only the partitions assigned to its local tasks.
A `GlobalKTable` is also an upsert view, but it is unpartitioned and fully replicated to every instance via a dedicated `GlobalStreamThread`.
It enables non-key (`KeyValueMapper`) joins without co-partitioning, at the cost of storing the full dataset on every node.

```java
StreamsBuilder builder = new StreamsBuilder();
KStream<String, Order> orders = builder.stream("orders", Consumed.with(Serdes.String(), orderSerde));
KTable<String, User> users = builder.table("users", Materialized.as("users-store"));
GlobalKTable<String, Country> countries = builder.globalTable(
    "countries", Materialized.as("countries-store")
);
```

**Q2: What are the four types of windows in Kafka Streams and when do you use each?**

Kafka Streams supports **Tumbling**, **Hopping**, **Sliding**, and **Session** windows, all evaluated on event time by default:
- **Tumbling windows** are fixed-size, non-overlapping, epoch-aligned intervals where every record falls into exactly one bucket; use them for discrete rollups like 5-minute billing totals.
- **Hopping windows** are fixed-size overlapping intervals advancing by a smaller step (`advanceBy`); use them for rolling moving averages or error rates updated every minute.
- **Sliding windows** come in two flavors: `SlidingWindows` for record-aligned aggregations that emit only when membership changes across `[t - diff, t]`, and `JoinWindows` for stream-stream joins within `|t1 - t2| <= diff`.
- **Session windows** are dynamically sized activity bursts separated by an inactivity gap (`SessionWindows`); use them for user clickstream sessions or IoT active cycles.

```java
// Tumbling (5m) and Hopping (5m size, 1m advance)
grouped.windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)));
grouped.windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1))
    .advanceBy(Duration.ofMinutes(1)));
// Sliding aggregation (5m difference) and Session (10m inactivity gap)
grouped.windowedBy(SlidingWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1)));
grouped.windowedBy(SessionWindows.ofInactivityGapAndGrace(Duration.ofMinutes(10), Duration.ofMinutes(2)));
```

**Q3: How does a KStream-KTable join work and what are the requirements?**

A `KStream-KTable` join performs a non-windowed, point-in-time lookup whenever a new record arrives on the `KStream`.
For each stream record with key `K`, the stream task queries the `KTable`'s local RocksDB state store for key `K` and invokes the `ValueJoiner`.
Critically, updates arriving on the `KTable` alone do not emit downstream records; only `KStream` arrivals trigger join evaluation.
To guarantee records with identical keys from both topics land on the exact same `StreamTask`, both topics must be **co-partitioned**:
- Identical partition counts across the stream and table topics.
- Identical key types, serialization formats, and partitioning strategy (default Murmur2).
Configure `max.task.idle.ms` (e.g., `1000`-`5000` ms) so a task pauses briefly if one topic lags in event time during catch-up.

```java
KStream<String, EnrichedOrder> enriched = orders.leftJoin(
    customersTable,
    (order, customer) -> new EnrichedOrder(
        order.id(),
        customer != null ? customer.tier() : "BASIC"
    ),
    Joined.with(Serdes.String(), orderSerde, customerSerde)
);
```

**Q4: How does exactly-once processing work in Kafka Streams?**

Setting `processing.guarantee=exactly_once_v2` guarantees that reading input offsets, updating RocksDB state, producing changelog entries, and writing sink records succeed or fail atomically within Kafka.
Internally, Kafka Streams enables `enable.idempotence=true`, `acks=all`, and a `transactional.id` on its producer while configuring input consumers with `isolation.level=read_committed`.
Every commit interval (`commit.interval.ms`, automatically lowered to `100` ms under EOS), the `StreamThread` writes sink records and state store changelog batches inside one open Kafka transaction.
It then registers the consumed input offsets inside that same transaction via `producer.sendOffsetsToTransaction(offsets, groupMetadata)` and commits.
If an instance crashes before commit, the transaction aborts, `read_committed` downstream readers ignore aborted writes, and the new owner restores state cleanly from committed changelog offsets.
Zombie instances are fenced by the transaction coordinator via KIP-447 consumer group metadata validation.

```java
Properties props = new Properties();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "billing-processor");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka-1:9092,kafka-2:9092");
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
props.put(StreamsConfig.REPLICATION_FACTOR_CONFIG, 3);
// Internally, Kafka Streams automatically sets commit.interval.ms = 100 and isolation.level = read_committed
```

**Q5: What is a RocksDB state store and how does it survive application restarts?**

RocksDB is an embedded C++ LSM-tree key-value engine used by Kafka Streams for persistent `KeyValueStore`, `WindowStore`, and `SessionStore` state.
Writes enter an in-memory MemTable and flush sequentially to immutable SSTable files under `state.dir/<application.id>/<task-id>/<store-name>/`.
Because local container or host disks can be wiped during pod rescheduling or hardware failure, every state store update is simultaneously written to a compacted Kafka **changelog topic** (`<application.id>-<storeName>-changelog`).
On startup, Kafka Streams checks the local `.checkpoint` file inside the task directory:
- If valid local RocksDB data exists, it replays only the delta from the checkpointed offset to the changelog head.
- If local storage is empty, it recreates RocksDB completely by replaying the changelog topic from offset 0 before resuming processing.
Configuring `num.standby.replicas >= 1` keeps warm shadow RocksDB copies on peer nodes for rapid failover.

```java
Materialized.<String, Long, KeyValueStore<Bytes, byte[]>>as("active-balances")
    .withKeySerde(Serdes.String())
    .withValueSerde(Serdes.Long());
// Backed by compacted topic: <application.id>-active-balances-changelog
```

**Q6: How does the TopologyTestDriver help in testing Kafka Streams applications?**

`TopologyTestDriver` (from `org.apache.kafka:kafka-streams-test-utils`) runs your compiled `Topology` synchronously in memory inside standard JUnit tests with zero broker or KRaft processes.
Through `TestInputTopic.pipeInput(key, value, timestamp)`, you inject records with deterministic event timestamps and controlled ordering.
This makes verifying out-of-order late arrivals, window boundary transitions, grace period drops, and session merges instantaneous and flake-free.
`TestOutputTopic.readRecordsToList()` and `readKeyValuesToMap()` assert emitted outputs directly, while `driver.getKeyValueStore(...)` inspects internal RocksDB or in-memory state stores without consumers.
When paired with Confluent's `MockSchemaRegistryClient`, you can also validate Avro or Protobuf schema serialization logic offline in CI.

```java
try (TopologyTestDriver driver = new TopologyTestDriver(topology, props)) {
    TestInputTopic<String, String> in = driver.createInputTopic(
        "in", new StringSerializer(), new StringSerializer()
    );
    TestOutputTopic<String, Long> out = driver.createOutputTopic(
        "out", new StringDeserializer(), new LongDeserializer()
    );
    in.pipeInput("k1", "hello kafka", Instant.parse("2026-01-10T10:00:00Z"));
    assertEquals(1L, out.readKeyValuesToMap().get("kafka"));
}
```

**Q7: What is the difference between KafkaTemplate and @KafkaListener in Spring Kafka?**

`KafkaTemplate<K, V>` is Spring's thread-safe **producer** template wrapping `ProducerFactory` and `KafkaProducer`.
Application services inject it to send records imperatively via `send(topic, key, payload)`, which returns a `CompletableFuture<SendResult<K, V>>` in Spring Kafka 3.x for async completion callbacks or transaction participation.
Conversely, `@KafkaListener` is Spring's declarative **consumer** abstraction managed by `ConcurrentKafkaListenerContainerFactory`.
Annotating a method causes Spring to start background `ConcurrentMessageListenerContainer` polling threads that handle consumer group subscriptions, rebalances, deserialization, and invocation of your handler.
Container properties control concurrency (`setConcurrency`) and offset commit timing (`AckMode.MANUAL_IMMEDIATE`), letting your listener call `acknowledgment.acknowledge()` only after business work completes.

```java
// Producer
kafkaTemplate.send("orders", order.id(), order)
    .whenComplete((result, ex) -> logResult(result, ex));

// Consumer
@KafkaListener(topics = "orders", groupId = "order-workers", containerFactory = "orderFactory")
public void handle(ConsumerRecord<String, Order> record, Acknowledgment ack) {
    processOrder(record.value());
    ack.acknowledge();
}
```

**Q8: How does DefaultErrorHandler with DeadLetterPublishingRecoverer work in Spring Kafka?**

When a `@KafkaListener` method throws an unhandled exception, `DefaultErrorHandler` intercepts it rather than crashing the listener container or skipping the record silently.
Driven by a `BackOff` policy such as `new FixedBackOff(1000L, 3L)`, it seeks the consumer partition back to the failed record offset, waits 1,000 ms, and retries delivery up to 3 times (4 total attempts).
Transient glitches like temporary database lock timeouts resolve automatically during retries without losing partition ordering.
If retries are exhausted—or immediately for exceptions marked via `addNotRetryableExceptions` such as `IllegalArgumentException` or `DeserializationException`—`DefaultErrorHandler` delegates to `DeadLetterPublishingRecoverer`.
The recoverer publishes the failing record to `<original-topic>.DLT` enriched with diagnostic headers (`kafka_dlt-exception-message`, `kafka_dlt-exception-stacktrace`, `kafka_dlt-original-offset`), and the error handler commits the original offset so consumption proceeds.

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(kafkaTemplate);
    DefaultErrorHandler errorHandler = new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3L));
    errorHandler.addNotRetryableExceptions(IllegalArgumentException.class, DeserializationException.class);
    errorHandler.setCommitRecovered(true);
    return errorHandler;
}
```

**Q9: What is processing.guarantee=exactly_once_v2 and how does it differ from v1?**

Both settings activate Kafka transactions in Kafka Streams to commit consumed offsets, state store changelogs, and sink output records atomically, but they differ fundamentally in producer granularity and scalability.
Under legacy `exactly_once` (v1, deprecated in Kafka 3.0 and removed in 4.0), Kafka Streams created one dedicated transactional `KafkaProducer` per **StreamTask** (per partition).
An instance handling 200 partitions across 4 threads maintained 200 transactional producers, 200 separate `transactional.id` registrations, and 200 broker connections—consuming excessive memory and slowing rebalances.
Introduced in Kafka 2.6 (`exactly_once_beta`, renamed `exactly_once_v2` in 3.0), `exactly_once_v2` creates only **one transactional `KafkaProducer` per `StreamThread`**.
It leverages KIP-447 (`sendOffsetsToTransaction(offsets, ConsumerGroupMetadata)`) on Kafka 2.5+ brokers to fence zombies via consumer group generation metadata rather than per-partition transactional IDs.
Thread-level transactional producers stay alive across task rebalances, dramatically accelerating failover and cutting coordinator overhead.

```java
// Requires Kafka brokers >= 2.5; uses one transactional producer per StreamThread
Properties props = new Properties();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "payments-eos");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka-1:9092");
props.put(StreamsConfig.PROCESSING_GUARANTEE_CONFIG, StreamsConfig.EXACTLY_ONCE_V2);
```

**Q10: How do Interactive Queries work in Kafka Streams?**

Interactive Queries expose materialized `KTable`s and windowed aggregations as a distributed, low-latency read store directly inside your application instances, avoiding redundant external read databases.
To enable cross-instance routing, configure each pod's `application.server` (`host:port`) in `StreamsConfig` and assign explicit store names via `Materialized.as("store-name")`.
When a REST or gRPC request arrives for key `K`:
1. Call `streams.queryMetadataForKey("store-name", K, keySerializer)` to identify the `HostInfo` of the active instance owning `K`'s partition.
2. If `activeHost` matches the local instance, acquire a read-only handle via `streams.store(StoreQueryParameters.fromNameAndType("store-name", QueryableStoreTypes.keyValueStore()))` and invoke `store.get(K)`.
3. If a remote instance owns the partition, forward the HTTP/gRPC call directly to `owner.host():owner.port()`.

```java
KeyQueryMetadata meta = streams.queryMetadataForKey("customer-spend", customerId, new StringSerializer());
if (meta.activeHost().equals(localHostInfo)) {
    ReadOnlyKeyValueStore<String, Double> store = streams.store(
        StoreQueryParameters.fromNameAndType("customer-spend", QueryableStoreTypes.keyValueStore())
    );
    return store.get(customerId);
}
return forwardToPeer(meta.activeHost(), customerId);
```

**Q11: What is the stream time and how does it affect windowing?**

**Stream time** is Kafka Streams' logical event-time clock tracked independently per `StreamTask`.
It initializes to `-1` and advances monotonically to the largest extracted timestamp seen across records processed by that task—it never moves backward and never ticks forward during idle periods when no records arrive.
Because window expiration depends on stream time rather than local wall-clock time, historical backfills and real-time processing produce identical deterministic window boundaries.
Each window `[start, end)` remains open only while `streamTime <= end + gracePeriod`.
Once an incoming record pushes `streamTime` past `end + gracePeriod`, the window closes permanently and `Suppressed.untilWindowCloses(...)` emits the finalized aggregate downstream.
For multi-input tasks (such as joins), set `max.task.idle.ms` so faster partitions pause briefly to keep event-time stream time aligned across inputs.

```java
// Stream time advances with record event timestamps; suppression emits only after windowEnd + grace
TimeWindows windows = TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(1));
grouped.windowedBy(windows)
    .count()
    .suppress(Suppressed.untilWindowCloses(Suppressed.BufferConfig.unbounded()));
```

**Q12: What is the grace period in windowed aggregations?**

The **grace period** specifies how long after a window's nominal end timestamp late or out-of-order records (judged by event time) continue to be accepted into that window's calculation.
Calling `TimeWindows.ofSizeWithNoGrace(Duration.ofMinutes(5))` sets grace to `0` ms, which means as soon as a record at `10:05:01` advances stream time past `10:05:00`, any slightly delayed event timestamped `10:04:58` is dropped immediately and counted under `dropped-records-total`.
Configuring `TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(2))` holds the `[10:00, 10:05)` window open until stream time crosses `10:07:00`, folding late arrivals into updated results.
Trade-off: longer grace periods retain window segments in RocksDB slightly longer and delay final emission when using `Suppressed.untilWindowCloses(...)` by the grace duration.
Always size your grace period using observed 99th-percentile producer delay plus mobile/network retry skew.

```java
// Window [10:00, 10:05) stays open until streamTime exceeds 10:07:00
TimeWindows.ofSizeAndGrace(Duration.ofMinutes(5), Duration.ofMinutes(2));
// Sliding aggregation tolerating 30 seconds of out-of-order arrival skew
SlidingWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(5), Duration.ofSeconds(30));
// Session window tolerating 1 minute of late arrival after gap closes
SessionWindows.ofInactivityGapAndGrace(Duration.ofMinutes(10), Duration.ofMinutes(1));
```

**Q13: What is the application.id in Kafka Streams and what does it control?**

`application.id` is the mandatory, cluster-wide unique identifier of a Kafka Streams application.
It controls four critical subsystems across Kafka and local storage:
1. **Consumer Group Identity**: Used as the `group.id` for the underlying `KafkaConsumer`s so all instances sharing `application.id` collaborate on partition and task assignment.
2. **Internal Topic Namespace**: Prefixes every automatically created repartition and state changelog topic (`<application.id>-<storeName>-changelog`, `<application.id>-<node>-repartition`).
3. **Local RocksDB Path**: Names the subdirectory inside `state.dir` (`<state.dir>/<application.id>/`) where local state stores and `.checkpoint` offsets reside.
4. **Client and Transaction Identity**: Acts as the default prefix for `client.id` and `transactional.id`.
Changing `application.id` starts a brand-new consumer group and empty state stores, whereas scaling out existing instances reuses the exact same `application.id`.

```java
// Multiple pods share "fraud-scoring-v2" to scale tasks across one consumer group and state namespace
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "fraud-scoring-v2");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka-1:9092");
props.put(StreamsConfig.STATE_DIR_CONFIG, "/var/lib/kafka-streams");
```

**Q14: How does Kafka Streams handle failures and stateful recovery?**

Kafka Streams isolates failures at both the `StreamThread` and cluster instance levels.
Inside a JVM, registering `streams.setUncaughtExceptionHandler(...)` lets you handle fatal runtime exceptions by choosing `REPLACE_THREAD` (restart a single failed thread), `SHUTDOWN_CLIENT`, or `SHUTDOWN_APPLICATION` across the cluster.
When an entire instance crashes, the Kafka group coordinator detects missed heartbeats (`session.timeout.ms`) and triggers an incremental cooperative rebalance via `StreamsPartitionAssignor`, reassigning orphaned active tasks to surviving nodes.
If `num.standby.replicas >= 1` is enabled, an instance already maintaining a warm `StandbyTask` RocksDB replica takes over with near-zero downtime.
Otherwise, the newly assigned owner reconstructs the RocksDB store from the compacted changelog topic (replaying only uncommitted deltas if a local `.checkpoint` exists) before resuming input consumption.

```java
streams.setUncaughtExceptionHandler(exception -> {
    if (exception instanceof org.apache.kafka.common.errors.TimeoutException) {
        return StreamsUncaughtExceptionHandler.StreamThreadExceptionResponse.REPLACE_THREAD;
    }
    return StreamsUncaughtExceptionHandler.StreamThreadExceptionResponse.SHUTDOWN_CLIENT;
});
```

**Q15: When would you choose Kafka Streams over Apache Flink?**

Choose **Kafka Streams** when your streaming pipeline is Kafka-centric (inputs and outputs live in Kafka, with external databases/storage bridged via Kafka Connect) and you want stream processing embedded directly inside standard JVM or Spring Boot microservices.
Because Kafka Streams runs inside your application container with zero separate master/worker clusters, Kubernetes autoscaling, CI/CD, and offline unit testing with `TopologyTestDriver` require dramatically less operational overhead.
Conversely, choose **Apache Flink** when your workload demands:
- Complex Event Processing (CEP) sequence patterns across millions of keys.
- Direct multi-source joins across heterogeneous non-Kafka systems (Kinesis, S3, Iceberg, JDBC) inside the compute layer.
- Multi-terabyte distributed state backed by asynchronous S3/HDFS incremental checkpoints exceeding single-node NVMe capacity, or a shared enterprise Flink SQL engine.
In short, Kafka Streams optimizes operational simplicity for microservice event processing, while Flink optimizes massive stateful analytics and heterogeneous streaming compute.

```java
// Kafka Streams embeds directly into any JVM microservice without an external compute cluster:
Topology topology = OrderAnalyticsTopology.buildOrderTopology();
KafkaStreams streams = new KafkaStreams(topology, props);
Runtime.getRuntime().addShutdownHook(new Thread(streams::close));
streams.start();
```
