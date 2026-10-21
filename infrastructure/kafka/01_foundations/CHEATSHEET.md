# Module 1: Foundations Cheatsheet

## Core Concepts Quick Reference

| Concept | Scope | Key Invariant / Behavior |
|---|---|---|
| **Broker** | Cluster node | Server owning partition logs; identified by `node.id` (`bootstrap.servers` entry). |
| **Topic** | Logical feed | Multi-producer, multi-subscriber stream divided into `N` partitions. |
| **Partition** | Physical shard | Ordered, immutable, append-only commit log; unit of consumer parallelism. |
| **Offset** | Partition-local | Monotonic `int64` (`0, 1, 2...`); cursor tracked in `__consumer_offsets`. |
| **Leader / Follower** | Per partition | 1 Leader serves client writes/reads; N-1 Followers pull via `Fetch`. |
| **ISR** | Per partition | Replicas caught up within `replica.lag.time.max.ms`; eligible for election. |
| **High Watermark (HW)** | Per partition | Highest offset replicated across all ISRs; consumers only read `< HW`. |
| **Segment** | On-disk chunk | `.log` (RecordBatches) + `.index` (sparse offsets) + `.timeindex` (timestamps). |
| **KRaft Quorum** | Cluster-wide | Built-in Raft quorum storing metadata in `__cluster_metadata` (no ZooKeeper). |

## Local Stack Startup (`docker-compose.yml`)

```bash
# Start Kafka (KRaft), Schema Registry (8081), and AKHQ UI (8080)
docker compose up -d

# Verify KRaft quorum leader & voters; open AKHQ UI at http://localhost:8080
docker exec -it kafka kafka-metadata-quorum --bootstrap-server localhost:9092 describe --status

# Stop stack (keep data) / Stop and wipe all volumes
docker compose down
docker compose down -v
```

## Essential Kafka CLI Commands

| Task | Command (`docker exec -it kafka ...` or local `*.sh`) |
|---|---|
| **Create Topic** | `kafka-topics --bootstrap-server localhost:9092 --create --topic orders.events --partitions 3 --replication-factor 1` |
| **Describe Topic** | `kafka-topics --bootstrap-server localhost:9092 --describe --topic orders.events` |
| **List Topics** | `kafka-topics --bootstrap-server localhost:9092 --list` |
| **Add Partitions** | `kafka-topics --bootstrap-server localhost:9092 --alter --topic orders.events --partitions 6` |
| **Produce Keyed** | `kafka-console-producer --bootstrap-server localhost:9092 --topic orders.events --property parse.key=true --property key.separator=:` |
| **Consume All** | `kafka-console-consumer --bootstrap-server localhost:9092 --topic orders.events --from-beginning --property print.key=true --property print.offset=true --property print.partition=true` |
| **List Groups** | `kafka-consumer-groups --bootstrap-server localhost:9092 --list` |
| **Check Lag** | `kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group billing-service` |
| **Reset Offsets** | `kafka-consumer-groups --bootstrap-server localhost:9092 --group billing-service --topic orders.events --reset-offsets --to-earliest --execute` |
| **Alter Topic Config** | `kafka-configs --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name orders.events --add-config retention.ms=86400000` |
| **Dump Log Segment** | `kafka-dump-log --files /var/lib/kafka/data/orders.events-0/00000000000000000000.log --print-data-log` |
| **Check KRaft Quorum** | `kafka-metadata-quorum --bootstrap-server localhost:9092 describe --replication` |

## Retention and Storage Configuration Reference

| Config (Broker / Topic Override) | Default | Meaning & Production Guidance |
|---|---|---|
| `cleanup.policy` | `delete` | `delete` (TTL/size), `compact` (latest per key), or `compact,delete`. |
| `log.retention.hours` / `retention.ms` | `168` h (7 days) | Max age based on segment **max timestamp**; `-1` disables time deletion. |
| `log.retention.bytes` / `retention.bytes` | `-1` (unlimited) | Max bytes **per partition** (multiply by partition count for topic budget). |
| `log.segment.bytes` / `segment.bytes` | `1073741824` (1 GB) | Roll threshold creating a new `.log/.index/.timeindex` segment triad. |
| `log.index.interval.bytes` | `4096` (4 KB) | Byte interval between sparse `.index` entries; lower = denser index. |
| `log.cleaner.delete.retention.ms` | `86400000` (24 h) | How long compacted topics retain `key:null` tombstones for consumers. |
| `log.cleaner.min.cleanable.dirty.ratio` | `0.5` | Ratio of uncompacted bytes before log cleaner compacts a closed log. |

## Replication and Durability Configuration Reference

| Config | Default | Production Recommendation | Purpose |
|---|---|---|---|
| `default.replication.factor` | `1` | `3` | Total copies of every partition across distinct brokers/racks. |
| `min.insync.replicas` | `1` | `2` | Minimum alive ISRs required to accept `acks=all` producer writes. |
| `unclean.leader.election.enable` | `false` | `false` | Blocks out-of-sync followers from becoming leader (prevents data loss). |
| `replica.lag.time.max.ms` | `30000` (30 s) | `30000` (or `10000`–`30000`) | Max time a follower can lag behind leader LEO before leaving ISR. |
| `offsets.topic.replication.factor` | `3` | `3` | Ensures `__consumer_offsets` survives broker failure (`min.isr=2`). |
| `broker.rack` | unset | AZ / Rack ID | Spreads partition replicas across independent availability zones. |

## Partition Assignment Strategies Comparison

| Strategy (`partition.assignment.strategy`) | Rebalance Protocol | Behavior & Trade-off |
|---|---|---|
| `RangeAssignor` | Eager (stop-the-world) | Per-topic contiguous ranges; uneven load if multi-topic counts don't divide evenly. |
| `RoundRobinAssignor` | Eager (stop-the-world) | Cycles across all partitions/consumers; even balance, high rebalance churn. |
| `StickyAssignor` | Eager (stop-the-world) | Balances partitions while minimizing reassignment movement. |
| `CooperativeStickyAssignor` | Cooperative (KIP-429) | **Recommended.** Only revokes moving partitions; unaffected partitions keep running. |

## Quick Admin Health Check (`confluent-kafka-python`)

```python
from confluent_kafka.admin import AdminClient

admin = AdminClient({"bootstrap.servers": "localhost:9092"})
meta = admin.list_topics(timeout=5)
print(f"Cluster={meta.cluster_id}, Controller={meta.controller_id}, Brokers={len(meta.brokers)}")
for name, topic in meta.topics.items():
    if not name.startswith("__"):
        print(f"  {name}: {len(topic.partitions)} partitions")
```
