# Module 01: Architecture and Inverted Index — Cheatsheet

## Inverted Index & Lucene Write-Path Stages

| Stage / File | Location | Searchable? | Durable on Disk? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `.tip` (FST Term Index) | Memory / mmap | Yes | Yes (segment file) | Prefix graph pointing into `.tim` dictionary blocks |
| `.tim` (Term Dictionary) | OS Page Cache | Yes | Yes | Sorted unique terms, `df`, `ttf`, postings offsets |
| `.doc` / `.pos` (Postings) | OS Page Cache | Yes | Yes | Delta/FOR-packed doc IDs, term freqs, token positions |
| `.liv` (Live Docs Bitset) | OS Page Cache | Yes | Yes | Tombstone bitset marking deleted docs until merge |
| Roaring Bitmap | Query Cache | Yes | No (rebuilt) | Hybrid array/bitmap/run bitset for fast `filter` cache |
| In-Memory Buffer | JVM Heap | No | No | Stages newly indexed inverted data before refresh |
| Translog (WAL) | Disk (`fsync`) | `GET` only | Yes (per request) | Crash-recovery replay log until next Lucene commit |
| `refresh` (default `1s`) | OS Page Cache | **Yes (NRT)** | No (no `fsync`) | Writes new immutable segment; makes docs searchable |
| `flush` (`512mb` translog) | Disk (`fsync`) | Yes | **Yes** | Commits `segments_N`, `fsync`s segments, truncates translog |
| Segment Merge | Background | Yes | Yes | Combines small segments; physically purges `.liv` deletes |

## Node Roles & Shard Concepts

| Concept / Role | Setting / Formula | Notes |
| :--- | :--- | :--- |
| `master` | `node.roles: ["master"]` | Cluster state & allocation; run 3 dedicated nodes |
| `data` / `data_hot` | `node.roles: ["data_hot"]` | Active writes & hot search (NVMe, high CPU) |
| `data_warm` / `data_cold` | `node.roles: ["data_warm"]` | Read-only older data (higher storage density) |
| `data_frozen` | `node.roles: ["data_frozen"]` | Searchable snapshots backed by object storage |
| `ingest` | `node.roles: ["ingest"]` | Pre-index ingest pipelines (grok, geoip, scripts) |
| `coordinating_only` | `node.roles: []` | Smart router + aggregation reduce; zero shards |
| Primary Routing | `hash(_routing) % num_primaries` | Murmur3Hash3; `_routing` defaults to `_id` |
| Master Quorum | `floor(master_eligible / 2) + 1` | Prevents split-brain; ES 7+/8+ manages automatically |
| Replication | `number_of_replicas: 1` | Never placed on same node as primary; scales reads + HA |
| Changing Shard Count | `_reindex` / `_split` / `_shrink` | Cannot edit `number_of_primary_shards` in place |

## CRUD, Optimistic Concurrency & `_bulk` API

| Action | HTTP Method & Path | Key Behavior |
| :--- | :--- | :--- |
| Create index | `PUT /idx` | Set `number_of_shards`, `number_of_replicas` |
| Upsert explicit ID | `PUT /idx/_doc/1` | Creates (`201`) or replaces full doc (`200`) |
| Insert-only | `PUT /idx/_create/1` | Fails with `409 Conflict` if ID exists |
| Auto-ID insert | `POST /idx/_doc` | Generates FlakeID; fastest for append-only writes |
| Real-time GET | `GET /idx/_doc/1` | Reads unrefreshed translog directly |
| Source only | `GET /idx/_source/1` | Returns JSON body without ES metadata |
| Partial update | `POST /idx/_update/1` | `{"doc": {...}}` or Painless `{"script": {...}}` |
| Delete doc | `DELETE /idx/_doc/1` | Marks tombstone in `.liv` until merge |
| Conditional write | `PUT /idx/_doc/1?if_seq_no=4&if_primary_term=1` | Optimistic concurrency; returns `409` on mismatch |
| Test refresh | `PUT /idx/_doc/1?refresh=wait_for` | Waits for next refresh (avoid `refresh=true` in prod) |
| Bulk write | `POST /_bulk` (`application/x-ndjson`) | Use `--data-binary`; trailing `\n` required |

```bash
# Bulk NDJSON: index/create/update = 2 lines, delete = 1 line, trailing \n mandatory
curl -X POST "http://localhost:9200/_bulk" -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"index":{"_index":"products","_id":"1"}}\n{"name":"Keyboard","price":149}\n{"update":{"_index":"products","_id":"1"}}\n{"doc":{"price":139}}\n{"delete":{"_index":"products","_id":"99"}}\n'
```

Always check `"errors": true` inside the JSON body even when HTTP status is `200 OK`.

## Cluster & `_cat` Inspection Endpoints

| Endpoint | What It Shows |
| :--- | :--- |
| `GET /_cat/health?v` | Status (`green`/`yellow`/`red`), node count, active/unassigned shards |
| `GET /_cat/nodes?v` | Node IPs, heap %, RAM %, CPU, load, roles (`m`, `d`, `h`, `w`, `i`), active master (`*`) |
| `GET /_cat/indices?v` | Health, status, primaries, replicas, `docs.count`, `docs.deleted`, store size |
| `GET /_cat/shards?v` | Exact shard-to-node placement, `STARTED`/`UNASSIGNED`, doc count, disk size |
| `GET /_cat/segments/{idx}?v` | Individual Lucene segments, live vs deleted tombstone docs, memory/size |
| `GET /_cat/thread_pool/write?v` | Active writes, queue depth, and rejected count (`429` diagnostics) |
| `GET /_cluster/allocation/explain` | Exact reason a shard is `UNASSIGNED` or stuck `yellow`/`red` |
| `GET /{idx}/_stats/refresh,flush,translog,merge` | Per-index Lucene lifecycle counters and timings |
| `POST /{idx}/_refresh` | Force immediate searchable segment creation |
| `POST /{idx}/_flush` | Force `fsync` + commit point + translog truncation |

## Docker Compose Quick-Start (ES 8.x Single-Node Lab)

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.3
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports: ["9200:9200"]
    volumes: ["esdata:/usr/share/elasticsearch/data"]
  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.3
    environment: ["ELASTICSEARCH_HOSTS=http://elasticsearch:9200"]
    ports: ["5601:5601"]
volumes:
  esdata:
```

```bash
docker compose up -d
curl -s "http://localhost:9200/_cat/health?v"
# Kibana Dev Tools: http://localhost:5601/app/dev_tools#/console
```
