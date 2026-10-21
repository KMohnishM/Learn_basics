# Kafka Consumers Cheatsheet

## Key Consumer Configurations

| Config | Default | Production Recommendation | What It Does |
| :--- | :--- | :--- | :--- |
| `bootstrap.servers` | `""` | Comma-separated 3+ brokers | Initial broker cluster endpoints for metadata discovery. |
| `group.id` | `null` | Unique service-scoped string | Identifies consumer group for partition sharing and offset commits. |
| `enable.auto.commit` | `true` | `false` | Controls background commits inside `poll()`; disable for reliability. |
| `auto.commit.interval.ms` | `5000` | `5000` (ignored if manual) | Interval between automatic offset commits when auto-commit is `true`. |
| `auto.offset.reset` | `latest` | `earliest` or `none` | Fallback position when no valid offset exists (`earliest`, `latest`, `none`). |
| `session.timeout.ms` | `45000` | `30000`–`45000` | Max broker wait for heartbeat before evicting consumer as dead. |
| `heartbeat.interval.ms` | `3000` | `<= session.timeout.ms / 3` | Frequency background thread sends heartbeats to Group Coordinator. |
| `max.poll.interval.ms` | `300000` | Workload-tuned (`60000`–`300000`) | Max time between `poll()` calls before consumer proactively leaves group. |
| `max.poll.records` | `500` | `50`–`500` | Max records returned per `poll()` call; tune to fit `max.poll.interval.ms`. |
| `partition.assignment.strategy` | `RangeAssignor` | `CooperativeStickyAssignor` | Assignor algorithm; CooperativeSticky avoids stop-the-world pauses. |
| `fetch.min.bytes` | `1` | `1` (low lat) / `65536+` (throughput) | Minimum bytes broker accumulates before returning a `FetchResponse`. |
| `fetch.max.wait.ms` | `500` | `100`–`500` | Max broker wait time if `fetch.min.bytes` is not yet satisfied. |
| `max.partition.fetch.bytes` | `1048576` | `1048576`–`4194304` | Max bytes returned per partition per fetch response. |
| `isolation.level` | `read_uncommitted` | `read_committed` (for txn topics) | Filters uncommitted/aborted transactional messages when `read_committed`. |

---

## Commit Strategy Comparison

| Strategy | Consistency | Throughput | Rebalance / Crash Behavior |
| :--- | :--- | :--- | :--- |
| Auto-commit (`enable.auto.commit=true`) | Weak | Very High | Reprocesses up to `5s` on crash; loses records if processed async. |
| `commitSync()` per batch | At-Least-Once | Medium | Reprocesses at most 1 batch; blocks thread on each RTT. |
| `commitAsync()` + `commitSync()` shutdown | At-Least-Once | High | Fast pipelining; synchronous final commit prevents clean-shutdown replay. |
| Per-message / chunk `commitSync(Map)` | At-Least-Once | Low | Minimal replay window (`0..N-1`); high `__consumer_offsets` write rate. |
| Offset stored in same DB transaction | Effectively-Once (DB) | Medium | Zero dual-write drift; requires `seek()` inside `onPartitionsAssigned`. |
| `sendOffsetsToTransaction()` | Exactly-Once (EOS) | Medium-Low | Atomic Kafka output + offset commit; aborted batches rolled back. |

---

## Partition Assignment Strategies

| Assignor | Distribution Scope | Rebalance Protocol | Partition Movement | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `RangeAssignor` | Per-topic numeric ranges | Eager (stop-the-world) | High | Skews first consumers heavily across many topics. |
| `RoundRobinAssignor` | Cyclic across all topics | Eager (stop-the-world) | High | Balanced only when group members share identical subscriptions. |
| `StickyAssignor` | Balanced + sticky | Eager (stop-the-world) | Minimal | Keeps existing assignments, still pauses all partitions briefly. |
| `CooperativeStickyAssignor` | Balanced + sticky | Cooperative (incremental) | Minimal | Only migrating partitions revoke; zero stop-the-world pause. |

---

## Consumer Group States

```text
  [Empty] ---(first JoinGroup)---> [PreparingRebalance] <---(member join/leave/timeout)---+
     ^                                      |                                             |
     | (all members leave)                  v (JoinGroup window ends)                     |
     +----------------------------- [CompletingRebalance]                                 |
     |                                      |                                             |
     |                                      v (SyncGroup succeeds)                        |
     +--------------------------------- [Stable] -----------------------------------------+
     |
     v (offsets expire or group deleted)
  [Dead]
```

---

## Quick Java Poll Loop Skeleton

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "orders-worker");
props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");
props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        CooperativeStickyAssignor.class.getName());

KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);
AtomicBoolean running = new AtomicBoolean(true);
Runtime.getRuntime().addShutdownHook(new Thread(() -> {
    running.set(false);
    consumer.wakeup();
}));

try {
    consumer.subscribe(List.of("orders-events"));
    while (running.get()) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(250));
        for (ConsumerRecord<String, String> r : records) {
            System.out.printf("partition=%d offset=%d key=%s value=%s%n",
                    r.partition(), r.offset(), r.key(), r.value());
        }
        if (!records.isEmpty()) {
            consumer.commitAsync((offsets, ex) -> {
                if (ex != null) { log.warn("Async commit error: {}", ex.getMessage()); }
            });
        }
    }
} catch (WakeupException e) {
    if (running.get()) { throw e; }
} finally {
    try { consumer.commitSync(); } finally { consumer.close(); }
}
```
