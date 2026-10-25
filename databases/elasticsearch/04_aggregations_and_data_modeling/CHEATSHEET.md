# Module 4 Cheatsheet: Aggregations and Data Modeling

## Metric, Bucket & Pipeline Aggregations

| Family | Aggregation | Notes / Key Tuning |
| --- | --- | --- |
| Metric | `avg`, `sum`, `min`, `max`, `value_count` | Single-value stats over `doc_values` |
| Metric | `stats` / `extended_stats` | Adds `variance`, `std_deviation_bounds` (`sigma`) |
| Metric | `cardinality` | HyperLogLog++; `precision_threshold` (default `3000`, max `40000`, ~`8 * threshold` bytes/bucket) |
| Metric | `percentiles` | TDigest; `percents: [50, 95, 99]`, `tdigest.compression` (default `100`) |
| Metric | `top_hits` | Top-N docs per bucket (limit `size` and `_source`) |
| Bucket | `terms` | `keyword`/num only (no `text`!); watch `shard_size` & `doc_count_error_upper_bound` |
| Bucket | `histogram` / `date_histogram` | `calendar_interval` (DST/month-aware) vs `fixed_interval` (exact ms); `min_doc_count: 0` + `extended_bounds` |
| Bucket | `range` / `date_range` / `filters` | `from` inclusive, `to` exclusive; `filters` creates named query slices |
| Bucket | `filter` vs `post_filter` | `filter` agg scopes sub-aggs only; `post_filter` filters `hits` after aggs (facets!) |
| Bucket | `nested` / `reverse_nested` | Step into nested object array, then back to root doc fields |
| Bucket | `composite` | Exact paginated high-cardinality buckets via `after_key` |
| Pipeline | `bucket_script` | SQL `SELECT` ratio math via `buckets_path` |
| Pipeline | `bucket_selector` | SQL `HAVING` filter dropping buckets via boolean script |
| Pipeline | `bucket_sort` | Sort/truncate buckets (`from`, `size`) |
| Pipeline | `moving_fn` / `derivative` / `cumulative_sum` | Sliding window (`MovingFunctions.unweightedAvg(values)`), delta, running sum |

Always set `"size": 0` for pure aggregation requests to skip the fetch phase and enable the shard request cache.

## `terms` Accuracy & `composite` Pagination

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "top_skus": {
      "terms": { "field": "sku", "size": 10, "shard_size": 100, "show_term_doc_count_error": true }
    },
    "paged_pairs": {
      "composite": {
        "size": 1000,
        "sources": [
          { "day": { "date_histogram": { "field": "created_at", "calendar_interval": "day" } } },
          { "region": { "terms": { "field": "region" } } }
        ],
        "after": { "day": 1764547200000, "region": "east" }
      }
    }
  }
}
```

## `nested` + `reverse_nested` Pattern

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "items_agg": {
      "nested": { "path": "items" },
      "aggs": {
        "by_cat": {
          "terms": { "field": "items.category" },
          "aggs": {
            "units": { "sum": { "field": "items.quantity" } },
            "root": {
              "reverse_nested": {},
              "aggs": { "regions": { "terms": { "field": "region" } } }
            }
          }
        }
      }
    }
  }
}
```

## Data Modeling Decision Matrix

| Pattern | Read / Agg Speed | Update Cost | Correlated Arrays | Use When |
| --- | --- | --- | --- | --- |
| Denormalize | Fastest | High (fan-out) | Flat only | Default: read-heavy, rare updates, point-in-time snapshots |
| App-side join | Fast (2 RTT) | Lowest | N/A | Shared entity mutates frequently, small fan-out |
| `nested` | Fast | Re-indexes whole doc | Yes | Small/medium correlated arrays (e.g., `order.items`) |
| `join` (parent-child) | Slow (5–10x) + heap | Independent | Yes | 1 parent : 100k+ volatile children (`?routing=parent_id`) |
| Data Streams + ILM | Fast (time-pruned) | Append-only | Per doc | Logs, metrics, traces, O(1) retention drops |

## Python `elasticsearch` 8.x: Bulk + `search_after` + PIT

```python
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

es = Elasticsearch("http://localhost:9200")

# High-throughput bulk indexing
actions = ({"_index": "orders", "_id": d["id"], "_source": d} for d in docs)
ok, errs = bulk(es, actions, chunk_size=500, max_chunk_bytes=5 * 1024 * 1024, raise_on_error=False)

# Stateless deep pagination
pit_id = es.open_point_in_time(index="orders", keep_alive="2m")["id"]
try:
    cursor = None
    while True:
        kw = {"size": 100, "pit": {"id": pit_id, "keep_alive": "2m"}, "sort": [{"created_at": "asc"}, {"_shard_doc": "asc"}]}
        if cursor:
            kw["search_after"] = cursor
        page = es.search(**kw)
        pit_id = page.get("pit_id", pit_id)
        hits = page["hits"]["hits"]
        if not hits:
            break
        cursor = hits[-1]["sort"]
finally:
    es.close_point_in_time(id=pit_id)
```
