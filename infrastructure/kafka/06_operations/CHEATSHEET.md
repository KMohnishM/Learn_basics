# Kafka Operations Cheatsheet

## 1. Schema Registry Compatibility Modes

| Mode | Guarantee | Permitted Avro Changes | Upgrade Order |
| :--- | :--- | :--- | :--- |
| **`BACKWARD`** (default) | New reads old | Add optional (w/ default), delete any | Consumers -> Producers |
| **`FORWARD`** | Old reads new | Add any, delete optional (w/ default) | Producers -> Consumers |
| **`FULL`** | Both Backward & Forward | Add/delete **only** fields w/ default | Any order |
| **`NONE`** | No checks | Any change accepted | Manual |
| **`*_TRANSITIVE`** | Valid against **all** prior versions | Same rules across full version history | Same as base mode |

## 2. Must-Know Kafka CLI Commands

| Purpose | Exact Command |
| :--- | :--- |
| **Create topic** | `kafka-topics.sh --bootstrap-server localhost:9092 --create --topic orders --partitions 6 --replication-factor 3 --config retention.ms=604800000` |
| **Describe / URPs** | `kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions` |
| **Add partitions** | `kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic orders --partitions 12` |
| **Update topic config** | `kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name orders --add-config cleanup.policy=compact` |
| **Console produce** | `kafka-console-producer.sh --bootstrap-server localhost:9092 --topic orders --property key.separator=: --property parse.key=true` |
| **Console consume** | `kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic orders --from-beginning --property print.key=true --property print.timestamp=true` |
| **Group lag** | `kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group` |
| **Reset offsets (ts)** | `kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group my-group --reset-offsets --to-datetime 2024-01-15T10:00:00.000 --topic orders --execute` |
| **Dump binary log** | `kafka-dump-log.sh --files /var/kafka/data/orders-0/00000000000000000000.log --print-data-log` |
| **Inspect log dirs** | `kafka-log-dirs.sh --bootstrap-server localhost:9092 --topic-list orders --describe` |
| **KRaft quorum** | `kafka-metadata-quorum.sh --bootstrap-server localhost:9092 --command-config admin.properties describe --status` |
| **Reassign + throttle** | `kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --reassignment-json-file plan.json --throttle 50000000 --execute` |
| **Verify reassignment** | `kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --reassignment-json-file plan.json --verify` |
| **Preferred leader** | `kafka-leader-election.sh --bootstrap-server localhost:9092 --election-type PREFERRED --all-topic-partitions` |

## 3. Critical Broker JMX & Exporter Metrics

| Metric | Threshold | Severity | Meaning |
| :--- | :--- | :--- | :--- |
| `OfflinePartitionsCount` | `> 0` | P1 Outage | Partitions without active leader |
| `ActiveControllerCount` | `!= 1` (cluster) | P1 Outage | `0` = no controller; `> 1` = split-brain |
| `UnderReplicatedPartitions` | `> 0` (> 1m) | Critical | Followers lagging or broker offline |
| `IsrShrinksPerSec` | Sustained `> 0` | Warning | GC pauses, slow disk, or network flaps |
| `NetworkProcessorAvgIdlePercent` | `< 0.30` | Warning | Raise `num.network.threads` |
| `RequestHandlerAvgIdlePercent` | `< 0.30` | Warning | Raise `num.io.threads` / check disk IOPS |
| `kafka_consumergroup_lag` | `> 10000` (5m) | Warning/Crit | Consumer falling behind ingress rate |

## 4. Kafka Connect REST API (`:8083`)

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/connectors` | `GET` | List deployed connectors |
| `/connectors` | `POST` | Create new connector (`name` + `config` JSON) |
| `/connectors/{name}/status` | `GET` | Check connector and task states (`RUNNING`/`FAILED`) |
| `/connectors/{name}/config` | `PUT` | Idempotent create or config update |
| `/connectors/{name}/restart?includeTasks=true&onlyFailed=true` | `POST` | Restart failed connector tasks |
| `/connectors/{name}/pause` | `PUT` | Pause ingestion without losing offsets |
| `/connectors/{name}` | `DELETE` | Remove connector |

## 5. Capacity Planning Formulas

```text
Ingress_Bps            = Messages_Per_Sec * Avg_Compressed_Msg_Bytes
Cluster_Disk_Write_Bps = Ingress_Bps * Replication_Factor
Network_Egress_Bps     = Ingress_Bps * ((Replication_Factor - 1) + Consumer_Groups)
Provisioned_Disk_Bytes = (Ingress_Bps * Retention_Sec * Replication_Factor * 1.10) / 0.70
Partition_Count        = max(Peak_Write / Part_Write_Limit, Peak_Read / Part_Read_Limit, Consumers)
Broker Partition Limit = <= 4,000 total replicas per broker
```

## 6. Security Quick Reference

```properties
# Broker KRaft TLS + SASL/SCRAM-SHA-512 + StandardAuthorizer
listeners=SASL_SSL://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
inter.broker.listener.name=SASL_SSL
sasl.enabled.mechanisms=SCRAM-SHA-512
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
super.users=User:admin;User:kafka-broker
allow.everyone.if.no.acl.found=false
```

```bash
# Add SCRAM user dynamically and grant read ACLs (topic + group)
kafka-configs.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --alter --add-config 'SCRAM-SHA-512=[iterations=8192,password=Secret!]' --entity-type users --entity-name app1
kafka-acls.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --add --allow-principal User:app1 --operation Read --operation Describe --topic orders
kafka-acls.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --add --allow-principal User:app1 --operation Read --group app1-group
```
