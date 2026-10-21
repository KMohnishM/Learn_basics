# Kafka Reliability Cheatsheet

## Delivery Semantics Comparison

| Semantic | Producer Config | Consumer Config | Data Loss Risk | Duplicate Risk | Latency |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **At-Most-Once** | `acks=0` or `retries=0` | `enable.auto.commit=false`; `commitSync()` *before* processing | High | None | Lowest |
| **At-Least-Once** | `acks=all`, `retries > 0` | `enable.auto.commit=false`; `commitSync()` *after* processing | None (of acked msgs) | Moderate (rebalance / crash) | Moderate |
| **Exactly-Once (EOS)** | `transactional.id` (`enable.idempotence=true`, `acks=all`) | `enable.auto.commit=false`, `isolation.level=read_committed`, `sendOffsetsToTransaction()` | None | None (Kafka-to-Kafka) | Highest |

---

## Production Zero-Data-Loss Durability Configs

| Layer / Setting | Recommended Value | Effect & Guarantee |
| :--- | :--- | :--- |
| Topic `replication.factor` | `3` | Copies each partition across 3 independent brokers / AZs. |
| Topic `min.insync.replicas` | `2` | Rejects `acks=all` writes (`NotEnoughReplicasException`) if ISR shrinks `< 2`. |
| Broker `unclean.leader.election.enable` | `false` | Refuses electing out-of-sync followers; prevents silent committed data truncation. |
| Broker `transaction.state.log.replication.factor` / `min.isr` | `3` / `2` | Protects `__transaction_state` durability and coordinator failover. |
| Producer `acks` | `all` (`-1`) | Leader waits until all currently active ISR members persist the batch. |
| Producer `enable.idempotence` | `true` | Assigns `(PID, sequence)` to deduplicate broker retries per partition. |
| Producer `delivery.timeout.ms` | `120000` | Bounds total send + retry duration; pair with `retries=Integer.MAX_VALUE`. |
| Consumer `enable.auto.commit` | `false` | Prevents committing offsets before processing & external DB writes succeed. |
| Consumer `isolation.level` | `read_committed` | Gates reads at `LSO` and filters out aborted transactional records. |

---

## EOS Two-Phase Commit Flow & Code Snippet

```text
1. initTransactions()         -> Coordinator allocates (PID, epoch+1), fences zombies
2. beginTransaction()         -> Opens client transaction state
3. send(outputRecord)         -> AddPartitionsToTxn + writes transactional batches
4. sendOffsetsToTransaction() -> AddOffsetsToTxn + TxnOffsetCommit (with groupMetadata)
5. commitTransaction()        -> Phase 1: PrepareCommit -> Phase 2: COMMIT markers -> LSO advances
```

```java
producer.initTransactions();
while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(250));
    if (records.isEmpty()) { continue; }
    try {
        producer.beginTransaction();
        Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
        for (ConsumerRecord<String, String> r : records) {
            producer.send(new ProducerRecord<>("out-topic", r.key(), r.value()));
            offsets.put(new TopicPartition(r.topic(), r.partition()),
                    new OffsetAndMetadata(r.offset() + 1));
        }
        producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
        producer.commitTransaction();
    } catch (ProducerFencedException | OutOfOrderSequenceException fatal) {
        running = false;
    } catch (KafkaException transientEx) {
        producer.abortTransaction();
        for (TopicPartition tp : records.partitions()) {
            consumer.seek(tp, records.records(tp).get(0).offset());
        }
    }
}
```

---

## Consumer Lag CLI Commands

```bash
# Per-partition CURRENT-OFFSET, LOG-END-OFFSET, and LAG:
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group

# Group coordinator state (Stable / PreparingRebalance) and member assignment:
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group --state
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group --members --verbose

# Reset offsets safely (only when group is Empty / stopped) using --dry-run first:
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group my-group \
  --topic orders --reset-offsets --to-datetime 2026-11-28T12:00:00.000 --dry-run
```

---

## Failure Scenario to Prevention Matrix

| Failure Scenario | Consequence Without Guard | Concrete Prevention |
| :--- | :--- | :--- |
| Producer `acks=1` + leader crash | Committed message lost before follower fetch | Set `acks=all`, `RF=3`, `min.insync.replicas=2`. |
| Retry after lost `ProduceResponse` | Duplicate records appended to partition | Enable `enable.idempotence=true` (`PID` + sequence dedup). |
| Zombie producer after GC pause | Interleaved or duplicated transactional writes | Set stable `transactional.id`; epoch fencing throws `ProducerFencedException`. |
| Unclean follower promoted | Truncated tail + skipped consumer offsets | Keep `unclean.leader.election.enable=false`. |
| Auto-commit + async worker queue | Unprocessed in-memory records skipped on crash | Set `enable.auto.commit=false`; commit after worker / DB commit. |
| Bad bytes inside `poll()` | Infinite `RecordDeserializationException` crash loop | Use `ByteArrayDeserializer` or catch exception, DLQ, and `seek(tp, offset + 1)`. |
| External DB crash before Kafka commit | Duplicate re-delivery on consumer restart | Store `(topic, partition, offset)` in same DB ACID transaction (`ON CONFLICT DO NOTHING`). |
