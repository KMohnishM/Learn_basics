# Apache Kafka

A practical, production-focused curriculum covering Apache Kafka from log-centric storage internals and KRaft mode through Java/Python clients, exactly-once transactions, Spring Kafka, Kafka Streams, and cluster operations.

## Module Map

| Module | Topic | Key Concepts |
|--------|-------|-------------|
| [01_foundations](./01_foundations/) | Foundations & KRaft | Commit log, brokers, topics, partitions, ISR, KRaft mode, `.log`/`.index` segments, zero-copy I/O, Docker Compose lab |
| [02_producers](./02_producers/) | Producers | RecordAccumulator, batching, `murmur2` & sticky partitioning, `acks`, idempotence, compression, Java & Python producers |
| [03_consumers](./03_consumers/) | Consumers | Consumer groups, `poll()` loop, manual commits, `ConsumerRebalanceListener`, `CooperativeStickyAssignor`, DLQ, multithreading |
| [04_reliability](./04_reliability/) | Reliability & EOS | Durability math, High Watermark vs LEO, Exactly-Once Semantics (EOS), `sendOffsetsToTransaction`, poison pills, lag |
| [05_kafka_streams](./05_kafka_streams/) | Kafka Streams & Spring | `KStream`, `KTable`, `GlobalKTable`, RocksDB state stores, windowing, joins, `TopologyTestDriver`, Spring for Apache Kafka |
| [06_operations](./06_operations/) | Operations & Ecosystem | Schema Registry, CLI reference, partition reassignment, Prometheus/JMX monitoring, Kafka Connect, Debezium CDC, MirrorMaker 2 |

## Recommended Study Order

```
1. Foundations       -- understand the immutable commit log, partitions, and spin up local KRaft Docker lab
2. Producers         -- build runnable Java & Python producers with batching, acks, and idempotence
3. Consumers         -- master the poll loop, manual offset commits, rebalance listeners, and DLQs
4. Reliability       -- implement end-to-end Exactly-Once Semantics (EOS) and idempotent consumers
5. Kafka Streams     -- write stateful windowed topologies, joins, and Spring Boot Kafka apps
6. Operations        -- manage Schema Registry, consumer lag, Debezium CDC, and production tuning
```

## Prerequisites

- Docker and Docker Compose (for the local KRaft + Schema Registry + AKHQ lab in Module 1)
- JDK 17+ and Maven/Gradle (for Java `kafka-clients`, Kafka Streams, and Spring Kafka examples)
- Python 3.10+ with `confluent-kafka` (for Python producer/admin examples)
