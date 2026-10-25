# Module 05: Operations, ILM, and the ELK Stack — Cheatsheet

Dense operational reference for JVM/shard sizing, ILM phases, `_cat` triage commands, bulk-indexing optimizations, and watermark/allocation recovery.

---

## 1. JVM, Shard Sizing, and Disk Watermark Rules

| Parameter | Rule / Default | Why It Matters |
| --- | --- | --- |
| JVM Heap (`-Xms` = `-Xmx`) | `<= 50%` physical RAM, **strictly `<= 31GB`** | Keeps Compressed OOPs enabled (4-byte pointers vs 8-byte); leaves 50%+ RAM for OS page cache (Lucene) |
| Shard size target | `10GB - 50GB` per shard | Balances parallel throughput against recovery/relocation speed |
| Shards per GB of heap | `<= 20` shards / GB heap (`~600` on 30GB heap) | Prevents oversharding, heap bloat, and master cluster-state lag (`cluster.max_shards_per_node` default `1000`) |
| `watermark.low` | `85%` disk used | Stops allocating **new** shards to the node |
| `watermark.high` | `90%` disk used | Actively **relocates** existing shards off the node |
| `watermark.flood_stage` | `95%` disk used | Locks indices with `read_only_allow_delete: true` (`FORBIDDEN/12`) |
| `breaker.total.limit` | `95%` real JVM heap | Rejects requests with HTTP 429 (`CircuitBreakingException`) before OOM crash |
| `breaker.fielddata.limit` | `40%` heap | Caps heap used by `fielddata: true` on `text` fields |
| `breaker.request.limit` | `60%` heap | Caps per-request aggregation/script memory |

Verify Compressed OOPs:

```text
GET _nodes/jvm?filter_path=nodes.*.name,nodes.*.jvm.mem.heap_max,nodes.*.jvm.using_compressed_ordinary_object_pointers
```

---

## 2. ILM Phases and Actions Summary

| Phase | Access Pattern | Typical Actions | Notes |
| --- | --- | --- | --- |
| **Hot** | Read + Write | `rollover` (`max_primary_shard_size`, `max_age`), `set_priority` (`100`) | Prefer `max_primary_shard_size` over `max_size` |
| **Warm** | Read-only | `readonly`, `shrink`, `forcemerge` (`max_num_segments: 1`), `allocate`, `set_priority` (`50`) | `min_age` counts from **rollover** time |
| **Cold** | Rare reads | `allocate` (`data_cold`, fewer replicas), `searchable_snapshot` (full mount), `set_priority` (`0`) | Cuts local disk/replica cost |
| **Frozen** | Archival reads | `searchable_snapshot` (partial mount on S3/GCS/Azure) | Small local cache; Enterprise/Cloud feature |
| **Delete** | Expired | `wait_for_snapshot` (`policy`), `delete` (`delete_searchable_snapshot: true`) | Pair with SLM policy for safety |

Inspect ILM state: `GET <index_or_datastream>/_ilm/explain` | Data streams: `GET _data_stream/<name>`

---

## 3. `_cat` and Cluster Troubleshooting Commands

| Goal | Command |
| --- | --- |
| Cluster color & pending tasks | `GET _cat/health?v` |
| Node CPU, heap, disk, shard count | `GET _cat/nodes?v&h=name,node.role,heap.percent,ram.percent,cpu,load_1m,disk.used_percent,shards` |
| Largest indices & deleted docs | `GET _cat/indices?v&s=store.size:desc&h=health,index,pri,rep,docs.count,docs.deleted,store.size` |
| Find unassigned shards | `GET _cat/shards?v&h=index,shard,prirep,state,node,unassigned.reason&s=state:desc` |
| Disk allocation per node | `GET _cat/allocation?v&s=disk.percent:desc` |
| HTTP 429 queue rejections | `GET _cat/thread_pool/write,search?v&h=node_name,name,active,queue,rejected,completed` |
| Circuit breaker trips | `GET _nodes/stats/breaker?human` |
| Pipeline dry-run (verbose) | `POST _ingest/pipeline/<name>/_simulate?verbose=true` |
| Snapshot verify / status | `POST _snapshot/<repo>/_verify` / `GET _snapshot/<repo>/<snap>/_status` |
| SLM manual run / stats | `POST _slm/policy/<policy>/_execute` / `GET _slm/stats` |

Cluster colors: **Green** = all primaries + replicas assigned | **Yellow** = replica unassigned (common on single-node!) | **Red** = primary unassigned (data unavailable).

---

## 4. Bulk Indexing Optimization Settings

```json
PUT target_backfill
{
  "settings": {
    "number_of_shards": 4,
    "number_of_replicas": 0,
    "refresh_interval": "-1",
    "codec": "best_compression"
  }
}
```

- Omit `_id` to use auto-generated IDs (avoids per-doc lookup); keep `_bulk` batches ~`5MB - 15MB`.
- Check bulk response `"errors": true` and retry item-level `429` with exponential backoff + jitter.
- Restore after backfill:

```json
PUT target_backfill/_settings
{
  "index": {
    "refresh_interval": "1s",
    "number_of_replicas": 1
  }
}
POST target_backfill/_refresh
```

---

## 5. Watermark Unlock and Allocation Explain Commands

Diagnose unassigned shard:

```json
GET _cluster/allocation/explain
{
  "index": "logs-app-prod-000014",
  "shard": 0,
  "primary": false
}
```

Retry shards stuck at `max_retry` after fixing root cause:

```json
POST _cluster/reroute?retry_failed=true
```

Unlock index **after freeing disk space below `high` watermark (90%)** (ES 7.4+/8.x auto-releases; use below to clear manually or confirm):

```json
PUT logs-app-prod/_settings
{
  "index.blocks.read_only_allow_delete": null
}
```

Single-node dev Yellow fix:

```json
PUT my_dev_index/_settings
{
  "index": { "number_of_replicas": 0 }
}
```

Restore snapshot to a renamed index:

```json
POST _snapshot/my_repo/snap_1/_restore
{
  "indices": "orders-2026",
  "rename_pattern": "orders-(.+)",
  "rename_replacement": "restored_orders_$1",
  "include_global_state": false
}
```
