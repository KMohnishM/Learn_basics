# Module 3 Cheatsheet: Query DSL and Relevance Scoring

## Query Context vs. Filter Context & `bool` Clauses

| Clause | Context | Computes `_score` | Filter Cache (Roaring Bitmap) | Logic |
| --- | --- | --- | --- | --- |
| `bool.must` | Query | Yes | No | AND (required) |
| `bool.should` | Query | Yes | No | OR (optional if `must`/`filter` present!) |
| `bool.filter` | Filter | No | Yes | AND (required) |
| `bool.must_not` | Filter | No | Yes | NOT (excluded) |
| `constant_score` | Filter | Fixed `boost` | Yes | Replaces score with constant |
| `boosting` | Query | Demotes negative | No | Keeps docs; multiplies by `negative_boost` |

Note: Set `"minimum_should_match": 1` whenever `should` sits next to `must` or `filter` and at least one `should` clause must match.

## Full-Text vs. Term-Level Queries

| Query | Category | Analyzed | Primary Use Case |
| --- | --- | --- | --- |
| `match` | Full-text | Yes | General prose (`operator`, `minimum_should_match`, `fuzziness`) |
| `match_phrase` | Full-text | Yes | Ordered tokens with optional `slop` position edits |
| `multi_match` | Full-text | Yes | Search multiple fields with `field^boost` |
| `simple_query_string` | Full-text | Yes | Safe public search box (`+`, `-`, `\|`, `"`, never throws) |
| `query_string` | Full-text | Yes | Power-user/internal syntax (throws on bad syntax; field risk) |
| `term` / `terms` | Term-level | No | Exact `keyword`, boolean, ID (fails on uppercase in `text`!) |
| `range` | Term-level | No | Numbers and date math (`now-7d/d` for stable caching) |
| `exists` | Term-level | No | Non-null indexed field check |
| `prefix` / `wildcard` | Term-level | No | Prefix or glob match (avoid leading `*` on keywords) |
| `fuzzy` | Term-level | No | Edit distance 0/1/2 (`AUTO`, `prefix_length: 1..2`) |

Date math rounding: `gte`/`gt`/`lt` with `/unit` rounds down (`00:00:00.000`); `lte` rounds up (`23:59:59.999`). Units: `y M w d h m s`.

## `multi_match` Types & `function_score`

| `multi_match` Type | Scoring Rule | Use Case |
| --- | --- | --- |
| `best_fields` (default) | Best single field + `tie_breaker * others` | Intent lives in one main field (`title^3`, `description`) |
| `most_fields` | Sum across all matching fields | Multi-analyzer sub-fields of the same attribute |
| `cross_fields` | Blended virtual field (term-centric) | Split entities (`first_name`, `last_name`) with `AND` |
| `phrase` / `phrase_prefix` | `dis_max` of phrase / prefix queries | Multi-field phrase or typeahead |

| `function_score` Key | Options |
| --- | --- |
| Functions | `weight`, `field_value_factor` (`log1p`, `sqrt`), `gauss`/`exp`/`linear` (`origin`, `offset`, `scale`, `decay`), `random_score` (`seed`, `field`), `script_score` |
| `score_mode` | `multiply` (default), `sum`, `avg`, `first`, `max`, `min` (combines functions) |
| `boost_mode` | `multiply` (default), `replace`, `sum`, `avg`, `max`, `min` (combines with query score) |

## Pagination Strategies

| Strategy | Depth Limit | Consistency | Cost per Page | Use Case |
| --- | --- | --- | --- | --- |
| `from` + `size` | 10,000 | No | `O(shards * (from + size))` | Shallow UI pages |
| `search_after` + `_pit` | Unlimited | Yes (snapshot) | `O(shards * size)` | Deep pagination, infinite scroll |
| `scroll` | Unlimited | Yes | High server state | Legacy batch exports only |

```text
1. POST /<index>/_pit?keep_alive=2m          -> returns pit_id
2. POST /_search  { pit, size, sort: [..., {"_shard_doc": "asc"}] }
3. Next page: pass returned pit_id + search_after: last_hit["sort"]
4. DELETE /_pit   { "id": pit_id }           -> release segments
```

## BM25 Defaults & Debugging

- Formula: `sum( IDF(q) * (f * (k1 + 1)) / (f + k1 * (1 - b + b * |D| / avgdl)) )`
- `k1` (default `1.2`): TF saturation ceiling (`k1 + 1`). Lower for titles (`0.6`), higher for long docs (`1.8`).
- `b` (default `0.75`): Length norm (`0.0` off, `1.0` full).
- Debug tools: `POST /<index>/_explain/<id>`, `"explain": true` (dev only), named queries (`"_name": "rule_a"`).

## Hybrid Search (BM25 + kNN + RRF, ES 8.x)

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "title": "wireless noise cancelling" } }],
      "filter": [{ "term": { "in_stock": true } }]
    }
  },
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, 0.85, 0.31, 0.04],
    "k": 50,
    "num_candidates": 200,
    "filter": { "term": { "in_stock": true } }
  },
  "rank": {
    "rrf": { "window_size": 100, "rank_constant": 60 }
  },
  "highlight": {
    "type": "unified",
    "pre_tags": ["<mark>"],
    "post_tags": ["</mark>"],
    "fields": { "title": { "number_of_fragments": 0 }, "description": {} }
  },
  "size": 10
}
```

RRF formula: `score(d) = sum(1 / (rank_constant + rank_r(d)))`. `rank.rrf` (8.8+) / `retriever.rrf` (8.14+) require Enterprise license; fuse top-K BM25 + kNN lists in Python on Basic.
