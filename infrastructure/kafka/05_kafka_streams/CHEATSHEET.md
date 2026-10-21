# Kafka Streams and Spring Kafka Cheatsheet

## 1. Core Abstractions: KStream vs. KTable vs. GlobalKTable

| Feature | `KStream<K, V>` | `KTable<K, V>` | `GlobalKTable<K, V>` |
| :--- | :--- | :--- | :--- |
| **Semantics** | Append-only event stream | Upsert changelog (null = delete) | Fully replicated upsert changelog |
| **Partitioning** | Partitioned across tasks | Partitioned across tasks | **Unpartitioned**; full copy per node |
| **Join constraints** | Co-partitioning required | Co-partitioning required | No co-partitioning; foreign-key OK |
| **State & Changelog** | Stateless (unless grouped/windowed) | Local RocksDB + `-changelog` topic | Local RocksDB; restores from source topic |
| **Primary use case** | Clicks, orders, transactions | Balances, user profiles, status | Small lookup/reference catalogs |

## 2. Window Types

| Window Type | Size | Overlap | Grace / Alignment | Typical Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Tumbling** | Fixed | None | Epoch-aligned; `TimeWindows.ofSizeAndGrace(s, g)` | 5-min billing totals |
| **Hopping** | Fixed | Yes (`advance < size`) | Epoch-aligned; `.advanceBy(a)` | Moving 5-min avg every 1m |
| **Sliding (Agg)** | Fixed diff | Record-driven | Record-aligned; `SlidingWindows.ofTimeDifferenceAndGrace(d, g)` | Burst velocity detection |
| **Sliding (Join)** | Fixed diff | Asymmetric/symmetric | `JoinWindows.ofTimeDifferenceAndGrace(d, g)` | Click-to-buy correlation |
| **Session** | Variable | None (merges gaps) | Gap-based; `SessionWindows.ofInactivityGapAndGrace(gap, g)` | User web/app sessions |

## 3. Join Semantics

| Join Pair | Operations | Windowed? | Co-Partitioned? | Trigger Side |
| :--- | :--- | :--- | :--- | :--- |
| **KStream - KStream** | `join`, `leftJoin`, `outerJoin` | Yes (`JoinWindows`) | Yes | Either stream |
| **KStream - KTable** | `join`, `leftJoin` | No (lookup) | Yes | `KStream` only |
| **KStream - GlobalKTable** | `join`, `leftJoin` | No (foreign-key) | **No** | `KStream` only |
| **KTable - KTable** | `join`, `leftJoin`, `outerJoin` | No (changelog) | Yes (unless FK join) | Either `KTable` |

## 4. Essential Kafka Streams Configuration

| Property | Default | Production Guidance |
| :--- | :--- | :--- |
| `application.id` | Required | Unique consumer `group.id`, changelog prefix, `state.dir` subdir |
| `bootstrap.servers` | Required | Seed broker endpoints (`host1:9092,host2:9092`) |
| `default.key.serde` / `default.value.serde` | `ByteArraySerde` | Default `Serdes.*` when DSL omits explicit serdes |
| `num.stream.threads` | `1` | Parallel threads per JVM instance (<= max input partitions) |
| `processing.guarantee` | `at_least_once` | Use `exactly_once_v2` on Kafka 2.5+ for atomic EOS |
| `statestore.cache.max.bytes` | `10485760` (10 MB) | Set `0` for immediate emit; higher to coalesce hot-key writes |
| `num.standby.replicas` | `0` | Set `1` for warm failover copies of RocksDB stores |
| `state.dir` | `/tmp/kafka-streams` | Persistent fast SSD path outside `/tmp` |
| `application.server` | `""` | `host:port` advertised for Interactive Queries routing |
| `max.task.idle.ms` | `0` | `1000`-`5000` to sync event time across multi-input joins |

## 5. Spring for Apache Kafka Quick Reference

| Component / Annotation | Role | Key Usage |
| :--- | :--- | :--- |
| `@EnableKafka` | Enables `@KafkaListener` parsing | Placed on `@Configuration` class |
| `KafkaTemplate<K, V>` | Thread-safe producer wrapper | `template.send(topic, key, val)` returns `CompletableFuture` |
| `@KafkaListener` | Annotation-driven consumer | `@KafkaListener(topics="orders", groupId="g1", containerFactory="cf")` |
| `ConcurrentKafkaListenerContainerFactory` | Configures threads, acks, errors | `setConcurrency(3)`, `AckMode.MANUAL_IMMEDIATE` |
| `DefaultErrorHandler` | Retry + recovery handler | `new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3L))` |
| `DeadLetterPublishingRecoverer` | Routes exhausted records to DLT | `new DeadLetterPublishingRecoverer(kafkaTemplate)` -> `<topic>.DLT` |
| `KafkaAdmin` + `NewTopic` | Auto-creates topics on startup | `TopicBuilder.name("orders").partitions(6).replicas(3).build()` |

```java
// Spring Kafka Listener + DLT Error Handler pattern
@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String, Object> template) {
    DefaultErrorHandler handler = new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(template),
        new FixedBackOff(1000L, 3L)
    );
    handler.addNotRetryableExceptions(IllegalArgumentException.class);
    return handler;
}
```

## 6. TopologyTestDriver Usage Pattern

```java
Properties props = new Properties();
props.put(StreamsConfig.APPLICATION_ID_CONFIG, "orders-test");
props.put(StreamsConfig.BOOTSTRAP_SERVERS_CONFIG, "dummy:9092");
props.put(StreamsConfig.STATESTORE_CACHE_MAX_BYTES_CONFIG, 0L);

try (TopologyTestDriver driver = new TopologyTestDriver(topology, props)) {
    TestInputTopic<String, String> in = driver.createInputTopic(
        "input-topic", Serdes.String().serializer(), Serdes.String().serializer()
    );
    TestOutputTopic<String, Long> out = driver.createOutputTopic(
        "output-topic", Serdes.String().deserializer(), Serdes.Long().deserializer()
    );

    in.pipeInput("cust-1", "event-a", Instant.parse("2026-01-10T10:00:00Z"));
    assertEquals(1L, out.readKeyValuesToMap().get("cust-1"));
    KeyValueStore<String, Long> store = driver.getKeyValueStore("counts-store");
    assertEquals(1L, store.get("cust-1"));
}
```
