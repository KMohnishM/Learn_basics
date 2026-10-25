# Module 3: Query DSL and Relevance Scoring

Elasticsearch exposes a rich JSON-based search language called **Query DSL**. Unlike SQL, which evaluates strict boolean predicates and leaves ordering to explicit `ORDER BY` clauses, Elasticsearch is built around Apache Lucene's **inverted index**, **columnar doc values**, and **probabilistic relevance ranking (BM25)**. Mastering Query DSL requires understanding two distinct dimensions of every clause you write:

1. **Analysis**: Whether the query text is passed through an analyzer before inverted index lookup (full-text queries vs. term-level queries).
2. **Context**: Whether the clause calculates a floating-point relevance score (`_score`) or evaluates a binary yes/no membership test (Query Context vs. Filter Context).

Every example in this module targets Elasticsearch **8.x** and uses the Python `elasticsearch` 8.x client with keyword arguments (not the deprecated 7.x `body=` parameter).

## Table of Contents

1. [Query Context vs. Filter Context](#1-query-context-vs-filter-context)
2. [Full-Text Queries](#2-full-text-queries)
3. [Term-Level Queries (Unanalyzed)](#3-term-level-queries-unanalyzed)
4. [Compound Queries and Score Tuning](#4-compound-queries-and-score-tuning)
5. [Relevance Scoring: TF-IDF to BM25](#5-relevance-scoring-tf-idf-to-bm25)
6. [Pagination, Sorting, and Highlighting](#6-pagination-sorting-and-highlighting)
7. [Vector and Hybrid Search (ES 8.x)](#7-vector-and-hybrid-search-es-8x)
8. [End-to-End Python Search Pipeline](#8-end-to-end-python-search-pipeline)
9. [Summary and Key Takeaways](#9-summary-and-key-takeaways)

---

## 0. Example Index Schema

Most queries in this module run against a `products` index with explicit mappings demonstrating `text`, `keyword` multi-fields, numeric, date, boolean, and `dense_vector` fields.

```json
PUT /products
{
  "settings": {
    "number_of_shards": 2,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "sku": { "type": "keyword" },
      "title": {
        "type": "text",
        "analyzer": "english",
        "fields": {
          "raw": { "type": "keyword" }
        }
      },
      "description": { "type": "text", "analyzer": "standard" },
      "brand": { "type": "keyword" },
      "category": { "type": "keyword" },
      "tags": { "type": "keyword" },
      "price": { "type": "scaled_float", "scaling_factor": 100 },
      "rating": { "type": "float" },
      "popularity_score": { "type": "integer" },
      "in_stock": { "type": "boolean" },
      "created_at": { "type": "date" },
      "location": { "type": "geo_point" },
      "embedding": {
        "type": "dense_vector",
        "dims": 4,
        "index": true,
        "similarity": "cosine",
        "index_options": {
          "type": "hnsw",
          "m": 16,
          "ef_construction": 100
        }
      }
    }
  }
}
```

---

## 1. Query Context vs. Filter Context

### 1.1 Theoretical Foundation

Every leaf or compound clause in Query DSL executes in one of two modes inside Lucene:

| Property | Query Context | Filter Context |
| --- | --- | --- |
| Question answered | "How well does this document match?" | "Does this document match?" (yes/no) |
| Computes `_score` | Yes (floating-point similarity score) | No (contributes `0.0` or neutral score) |
| Cacheable in Lucene Filter Cache | No (scores depend on sibling queries and corpus stats) | Yes (stored as compact bitsets per immutable segment) |
| CPU cost | Higher (term stats, norms, BM25 math, priority queue scoring) | Much lower (bitwise `AND`/`OR`/`AND NOT` on Roaring Bitmaps) |
| Typical DSL locations | Top-level `query`, `bool.must`, `bool.should` | `bool.filter`, `bool.must_not`, `constant_score.filter`, `knn.filter` |

#### Why the Lucene Filter Cache Is So Fast

Lucene stores an index as a collection of immutable **segments**. When a filter clause executes repeatedly against a segment, Elasticsearch records the matching document IDs as a **Roaring Bitmap** (a compressed bitset) inside the node-level **Query Cache** (historically called the Filter Cache).

Subsequent searches reusing the exact same filter clause on unchanged segments skip inverted-index posting traversal and BM25 calculation completely. Instead, Lucene reads the cached bitset and combines it with other filters via CPU-level bitwise operations.

Note on caching heuristics:

- Elasticsearch does not cache every one-off filter on tiny segments. By default, a segment must have at least `10,000` documents (or hold at least `3%` of the total shard documents), and a query must appear frequently enough (using a history ring buffer, typically seen multiple times) before its bitset is cached.
- Because segments are immutable, cached bitsets never need invalidation; they are simply dropped when a segment merges or is deleted.
- Full-text scoring queries cannot be cached this way because `_score` is sensitive to dynamic corpus-wide statistics and boosting context.

> **Engineering Best Practice**: Always push exact matches (`term`, `terms`), numeric/date ranges (`range`), boolean flags (`in_stock: true`), and existence checks (`exists`) into `bool.filter` or `bool.must_not`. Reserve `bool.must` and `bool.should` exclusively for clauses that should influence ranking.

### 1.2 Practical Request: Separating Relevance from Constraints

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "wireless noise cancelling headphones" } }
      ],
      "filter": [
        { "term": { "in_stock": true } },
        { "term": { "category": "audio" } },
        { "range": { "price": { "gte": 100, "lte": 400 } } },
        { "range": { "created_at": { "gte": "now-180d/d" } } }
      ],
      "must_not": [
        { "term": { "brand": "discontinued_co" } }
      ]
    }
  }
}
```

In the request above:
- `must` runs in **Query Context** and computes the BM25 `_score` from `title`.
- `filter` and `must_not` run in **Filter Context**: zero scoring math, full eligibility for Lucene's bitset cache.

Notice a common pitfall with `now` inside `range` filters: an exact timestamp like `"gte": "now-180d"` changes every millisecond and **defeats the cache**. Rounding with date math (`"now-180d/d"`) snaps the boundary to the start of the day so every request during that 24-hour window generates an identical cache key.

### 1.3 Python Client Example

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("http://localhost:9200")

response = es.search(
    index="products",
    query={
        "bool": {
            "must": [
                {"match": {"title": "wireless noise cancelling headphones"}}
            ],
            "filter": [
                {"term": {"in_stock": True}},
                {"term": {"category": "audio"}},
                {"range": {"price": {"gte": 100, "lte": 400}}},
                {"range": {"created_at": {"gte": "now-180d/d"}}},
            ],
            "must_not": [
                {"term": {"brand": "discontinued_co"}}
            ],
        }
    },
    size=10,
)

for hit in response["hits"]["hits"]:
    print(f"score={hit['_score']:.4f} title={hit['_source']['title']}")
```

---

## 2. Full-Text Queries

Full-text queries are designed for unstructured human prose indexed as `text` fields. Before touching the inverted index, Elasticsearch runs the search input through an **analyzer** (usually the same analyzer configured on the target field) to tokenize, lowercase, stem, and strip stopwords.

### 2.1 The `match` Query

`match` is the workhorse full-text query. By default, tokens are combined with boolean `OR`, meaning matching any single token qualifies a document (though matching more tokens increases `_score`).

Key parameters:
- `operator`: `"OR"` (default) or `"AND"` (every analyzed token must appear).
- `minimum_should_match`: Fine-grained middle ground between `OR` and `AND`. Accepts integers (`2`), negative integers (`-1` = all but 1), percentages (`"75%"`), and conditional combinations (`"2<75%"` = require all if 1-2 clauses, else 75% rounded down).
- `fuzziness`: Handles typos using Damerau-Levenshtein edit distance (`0`, `1`, `2`, or `"AUTO"`).
- `prefix_length`: Leading characters that must match exactly before fuzzy matching kicks in (dramatically reduces candidate term expansion).
- `zero_terms_query`: Controls behavior when analysis removes every token (e.g., searching `"the and of"` against a stopword analyzer). Default is `"none"`; set to `"all"` to match all docs instead.

```json
POST /products/_search
{
  "query": {
    "match": {
      "title": {
        "query": "mechanical ergnomic keyboard",
        "operator": "OR",
        "minimum_should_match": "2<75%",
        "fuzziness": "AUTO",
        "prefix_length": 1,
        "max_expansions": 50
      }
    }
  }
}
```

### 2.2 The `match_phrase` Query

Whereas `match` treats text as an unordered bag of tokens, `match_phrase` inspects the **position list** stored in the inverted index to require:
1. All analyzed query terms are present.
2. They appear in the **exact order** and **exact adjacency** (relative position offset `1`).

The `slop` parameter relaxes adjacency by specifying the maximum total number of **position moves** permitted to align the indexed terms with the query sequence.

Example with indexed text `"quick brown fox jumps"`:
- Token positions: `quick(0), brown(1), fox(2), jumps(3)`.
- Query `"quick fox"` with `slop: 0` fails (`fox` is at position 2 instead of 1).
- Query `"quick fox"` with `slop: 1` succeeds (1 move shifts `fox` adjacent to `quick`).
- Reversing order (`"fox quick"`) requires `slop: 2` (move `fox` left onto `quick`, then one more position left past `quick` — transposition costs **2** positions).

Stopword removal creates **position gaps** if `enable_position_increments` is true (default). `"the fox and hound"` might index `fox(1), hound(3)`, so phrase `"fox hound"` matches only with `slop: 1` unless analyzed with the same stopword filter (which preserves the gap in the phrase query too).

```json
POST /products/_search
{
  "query": {
    "match_phrase": {
      "description": {
        "query": "active noise cancellation",
        "slop": 2
      }
    }
  }
}
```

A variant, `match_phrase_prefix`, treats the final term as a prefix for simple search-as-you-type autocomplete (though `search_as_you_type` field types or edge n-grams are preferred at high QPS).

### 2.3 The `multi_match` Query

Real user searches rarely target a single field. `multi_match` runs a query across multiple fields with optional per-field weights using caret notation (e.g., `"title^3"`). Its `type` parameter dramatically changes scoring and matching semantics:

| `type` | Scoring Strategy | Underlying Query | Best Use Case |
| --- | --- | --- | --- |
| `best_fields` (default) | Highest score from any single field, plus `tie_breaker * sum(other_fields)` | `dis_max` | Search where one field holds the main intent (e.g., `title^3`, `description`) |
| `most_fields` | Sum of scores across every matching field | `bool.should` | Searching multiple analysis representations of the same content (e.g., `title`, `title.stemmed`, `title.ngram`) |
| `cross_fields` | Treats fields with the same analyzer as one virtual big field; blends IDF | Term-centric | Structured entities split across columns (e.g., `first_name` + `last_name`, or `street` + `city` + `zip`) |
| `phrase` | Runs `match_phrase` on each field and takes best score (with `tie_breaker`) | `dis_max` of `match_phrase` | High-precision multi-field phrase matching |
| `phrase_prefix` | Runs `match_phrase_prefix` per field | `dis_max` | Multi-field typeahead |
| `bool_prefix` | Runs `match_bool_prefix` (last term prefix, others unordered) | `dis_max` | `search_as_you_type` sub-fields |

#### Understanding `tie_breaker`

With `best_fields`, `tie_breaker: 0.0` (default) ignores secondary field matches completely. Setting `tie_breaker: 0.3` computes:

```text
score = max_field_score + 0.3 * sum(other_matching_field_scores)
```

This rewards documents matching the intent across both `title` and `description` without letting a noisy repeated mention in `description` overwhelm a clean `title` hit.

```json
POST /products/_search
{
  "query": {
    "multi_match": {
      "query": "sony wireless headphones",
      "fields": ["title^3", "brand^2", "description"],
      "type": "best_fields",
      "tie_breaker": 0.3,
      "minimum_should_match": "2<75%"
    }
  }
}
```

For multi-field entity lookup where `"john"` is in `first_name` and `"doe"` is in `last_name`, `best_fields` with `operator: "AND"` fails (neither field contains both tokens). Switching to `cross_fields` succeeds:

```json
POST /customers/_search
{
  "query": {
    "multi_match": {
      "query": "john doe",
      "type": "cross_fields",
      "fields": ["first_name", "last_name"],
      "operator": "and"
    }
  }
}
```

### 2.4 `query_string` vs. `simple_query_string`

Both parse Lucene query syntax (`+`, `-`, `"exact phrase"`, `AND`/`OR`, grouping parentheses). The critical difference is **error handling and security** when exposing search directly to end users.

| Aspect | `query_string` | `simple_query_string` |
| --- | --- | --- |
| Malformed syntax (e.g., unmatched `"` or `(`) | Throws HTTP 400 `query_shard_exception` | Never throws syntax errors; ignores invalid operators |
| Field targeting syntax (`field:value`) | Enabled (risk: users can probe internal/unindexed fields) | Disabled by design |
| Regular expressions / leading wildcards | Supported (DoS / CPU amplification risk) | Controlled cleanly via `flags` |
| Operator syntax | Verbose (`AND`, `OR`, `NOT`, `+`, `-`, `~`) | Compact (`+`, `|`, `-`, `"`, `*`, `~`, `()`) |
| Safe for public search box | No (strictly for internal/power-user tools) | Yes (built specifically for public user input) |

```json
POST /products/_search
{
  "query": {
    "simple_query_string": {
      "query": "headphones +wireless -refurbished \"noise cancel\"~2",
      "fields": ["title^3", "description"],
      "default_operator": "and",
      "flags": "AND|OR|NOT|PHRASE|PRECEDENCE|SLOP"
    }
  }
}
```

### 2.5 Python Example: Comparing Full-Text Queries

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("http://localhost:9200")

def run_search(label, query_dsl):
    res = es.search(index="products", query=query_dsl, _source=["title"], size=5)
    hits = [(round(h["_score"], 2), h["_source"]["title"]) for h in res["hits"]["hits"]]
    print(f"[{label}] -> {hits}")

run_search("match_or", {"match": {"title": "wireless headphones"}})
run_search("match_phrase_slop", {"match_phrase": {"title": {"query": "wireless headphones", "slop": 1}}})
run_search("multi_match", {
    "multi_match": {
        "query": "sony wireless headphones",
        "fields": ["title^3", "description"],
        "type": "best_fields",
        "tie_breaker": 0.3,
    }
})
run_search("simple_qs", {
    "simple_query_string": {
        "query": "headphones +wireless -wired",
        "fields": ["title^2", "description"],
        "default_operator": "and",
    }
})
```

---

## 3. Term-Level Queries (Unanalyzed)

Term-level queries search the inverted index **verbatim**. They do **not** analyze the query value. They are ideal for structured data (`keyword`, numbers, booleans, dates, IP addresses) and almost always belong in `bool.filter`.

### 3.1 The Classic Trap: Running `term` on a `text` Field

Suppose a document stores `"title": "Apple MacBook Pro"`.

1. Because `title` is type `text` with the `standard` analyzer, Elasticsearch indexes three lowercase tokens: `apple`, `macbook`, `pro`.
2. You run `{"term": {"title": "Apple"}}`.
3. `term` bypasses the analyzer and searches the inverted index for the exact byte sequence `"Apple"` (capital `A`).
4. Result: **0 hits**.
5. Even `"Apple MacBook"` returns **0 hits** because no single token contains a space.

**Fix**: Either query the `.raw` `keyword` sub-field (`"term": {"title.raw": "Apple MacBook Pro"}`) for exact matching, or use `match` (`"match": {"title": "Apple"}`) when you want analyzed matching.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "brand": "Sony" } },
        { "terms": { "category": ["audio", "wearables"] } },
        { "term": { "title.raw": "Sony WH-1000XM5 Headphones" } }
      ]
    }
  }
}
```

#### `terms` Lookup

`terms` matches any value in an array (SQL `IN (...)`). For large allowlists (hundreds or thousands of IDs), store them in a separate document and use **terms lookup** to avoid shipping huge JSON payloads on every request:

```json
POST /products/_search
{
  "query": {
    "terms": {
      "sku": {
        "index": "featured_lists",
        "id": "holiday_campaign",
        "path": "allowed_skus"
      }
    }
  }
}
```

### 3.2 `range` and Date Math

`range` supports `gte` (`>=`), `gt` (`>`), `lte` (`<=`), and `lt` (`<`) on numeric, date, IP, and even keyword fields. For dates, Elasticsearch supports **date math** expressions relative to `now` or an explicit anchor date separated by `||`.

| Symbol | Meaning | Example |
| --- | --- | --- |
| `now` | Current UTC instant | `now` |
| `-` / `+` | Subtract / add duration (`y`, `M`, `w`, `d`, `h`/`H`, `m`, `s`) | `now-7d`, `now+2h` |
| `/unit` | Round down to start of unit (`gte`/`gt`) or up to end of unit (`lte`/`lt`) | `now-7d/d`, `now/M` |
| `\|\|` | Anchor explicit date before applying math | `"2026-01-15\|\|+1M/M"` |

Note the subtle rounding rule:
- `"gte": "now-1d/d"` rounds **down** to `00:00:00.000` yesterday.
- `"lte": "now-1d/d"` rounds **up** to `23:59:59.999` yesterday (inclusive upper bound).
- `"lt": "now/d"` rounds down to `00:00:00.000` today (exclusive upper bound).

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "price": { "gte": 50, "lt": 500 }
          }
        },
        {
          "range": {
            "created_at": {
              "gte": "now-30d/d",
              "lte": "now/d",
              "time_zone": "+05:30"
            }
          }
        }
      ]
    }
  }
}
```

### 3.3 `exists`

Matches documents that contain at least one **indexed** non-null value for a field. Note that empty strings (`""`) on `keyword` fields count as existing, whereas `null`, `[]`, and missing keys do not exist unless the mapping defines a `null_value` substitute.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "exists": { "field": "location" } }
      ],
      "must_not": [
        { "exists": { "field": "discontinued_at" } }
      ]
    }
  }
}
```

### 3.4 `prefix`, `wildcard`, and `fuzzy`

These term-level queries rewrite into a union of matching terms from the segment's term dictionary:

- **`prefix`**: Matches terms starting with an exact byte prefix (fast on keyword fields with `index_prefixes` enabled).
- **`wildcard`**: Supports `*` (zero or more chars) and `?` (single char). **Warning**: Leading wildcards (`"*phone*"`) force a full scan of the term dictionary and can kill cluster CPU. If substring matching is a core requirement, map the field as type `wildcard` (ES 7.9+/8.x, which indexes n-grams under the hood) or use an `ngram` analyzer.
- **`fuzzy`**: Finds terms within a specified **Damerau-Levenshtein edit distance** (`0`, `1`, or `2` — insertions, deletions, substitutions, or adjacent transpositions). `prefix_length` locks the first N characters to cut the search space drastically.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "prefix": { "sku": { "value": "AUD-" } } },
        { "wildcard": { "sku": { "value": "AUD-202?-*", "case_insensitive": true } } }
      ],
      "should": [
        {
          "fuzzy": {
            "brand": {
              "value": "Sonny",
              "fuzziness": "AUTO",
              "prefix_length": 1,
              "transpositions": true,
              "max_expansions": 50
            }
          }
        }
      ]
    }
  }
}
```

How `fuzziness: "AUTO"` resolves edit distance by query term length:
- Length `0` to `2`: `0` edits (must match exactly)
- Length `3` to `5`: `1` edit
- Length `> 5`: `2` edits

You can customize these thresholds with `"AUTO:4,7"` (1 edit starting at 4 chars, 2 edits starting at 7 chars).

---

## 4. Compound Queries and Score Tuning

Compound queries wrap leaf queries (or other compound queries) to compose complex boolean logic and reshape `_score`.

### 4.1 The `bool` Query

`bool` is the core structural combinator in Query DSL:

| Clause | Context | Contributes to `_score` | Semantics |
| --- | --- | --- | --- |
| `must` | Query | Yes | Must match (logical `AND`) |
| `filter` | Filter | No (cached) | Must match (logical `AND`) |
| `should` | Query | Yes | Boosts score (logical `OR`); requirement depends on siblings |
| `must_not` | Filter | No (cached) | Must NOT match (logical `NOT`) |

#### The Subtle `should` + `minimum_should_match` Rule

This rule trips up almost every Elasticsearch newcomer:

- If a `bool` query has **no `must` and no `filter` clauses**, at least **`1`** `should` clause must match (`minimum_should_match` defaults to `1`).
- If a `bool` query has **at least one `must` or `filter` clause**, **`should` becomes completely optional** (`minimum_should_match` defaults to `0`). Matching `should` clauses only add to `_score`!
- Note: `must_not` alone does **not** change the default from `1` to `0`.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "in_stock": true } }
      ],
      "should": [
        { "term": { "tags": "featured" } },
        { "term": { "tags": "bestseller" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

Without `"minimum_should_match": 1`, the query above would return **every** in-stock product (even ones tagged with neither `featured` nor `bestseller`), because `filter` is present!

### 4.2 `constant_score`

Wraps a Filter Context query and assigns every matching document an identical fixed score equal to `boost` (default `1.0`). Use this when you want pure structured matching without TF-IDF/BM25 skew, or when combining multiple uniform-weight signals inside `bool.should`.

```json
POST /products/_search
{
  "query": {
    "constant_score": {
      "filter": { "term": { "tags": "editors_pick" } },
      "boost": 1.5
    }
  }
}
```

### 4.3 `boosting`

Unlike `bool.must_not` (which **excludes** documents entirely), the `boosting` query **keeps** documents matching `negative` in the result set, but multiplies their score by `negative_boost` (must be between `0.0` and `1.0`).

Use cases: demoting out-of-season items, refurbished hardware, or older software versions without hiding them when users explicitly need them.

```json
POST /products/_search
{
  "query": {
    "boosting": {
      "positive": {
        "match": { "title": "laptop" }
      },
      "negative": {
        "term": { "tags": "refurbished" }
      },
      "negative_boost": 0.25
    }
  }
}
```

A refurbished laptop matching `"laptop"` with original score `4.0` stays in the results with score `4.0 * 0.25 = 1.0`.

### 4.4 `function_score`

`function_score` modifies the `_score` returned by an inner `query` using one or more mathematical functions. It is the standard tool for blending **text relevance** with **business signals** (popularity, ratings, recency, distance, controlled randomness).

#### Available Scoring Functions

1. `weight`: Multiplies by a constant number (great paired with a `filter`).
2. `field_value_factor`: Uses a numeric document field (`popularity_score`, `rating`, `sales_count`), transformed with a `modifier` (`none`, `log`, `log1p`, `log2p`, `ln`, `ln1p`, `ln2p`, `square`, `sqrt`, `reciprocal`) so viral outliers do not crush text relevance.
3. Decay functions (`gauss`, `exp`, `linear`): Smoothly reduce score based on distance from an ideal `origin` (date, number, or `geo_point`).
   - `origin`: Point of maximum score (`1.0`).
   - `offset`: Flat plateau around `origin` where score stays `1.0`.
   - `scale`: Distance beyond `offset` where the score drops to `decay`.
   - `decay`: Multiplier value at `origin +/- (offset + scale)` (default `0.5`).
4. `random_score`: Reproducible pseudo-random shuffling when given `seed` + unique `field` (ideal for pagination-stable randomized discovery feeds).
5. `script_score`: Custom Painless script formula (highest flexibility, highest CPU cost).

#### `score_mode` vs. `boost_mode`

- `score_mode`: How multiple functions in the `functions` array combine with each other (`multiply` [default], `sum`, `avg`, `first`, `max`, `min`).
- `boost_mode`: How the combined function score merges with the inner `query`'s BM25 score (`multiply` [default], `replace`, `sum`, `avg`, `max`, `min`).
- `max_boost`: Caps the combined function score to prevent runaway boosts.
- `min_score`: Drops documents whose final score falls below the threshold.

```json
POST /products/_search
{
  "query": {
    "function_score": {
      "query": {
        "match": { "title": "wireless headphones" }
      },
      "functions": [
        {
          "filter": { "term": { "tags": "featured" } },
          "weight": 1.4
        },
        {
          "field_value_factor": {
            "field": "popularity_score",
            "factor": 0.1,
            "modifier": "log1p",
            "missing": 1
          }
        },
        {
          "gauss": {
            "created_at": {
              "origin": "now",
              "offset": "7d",
              "scale": "90d",
              "decay": 0.5
            }
          }
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "multiply",
      "max_boost": 5.0
    }
  }
}
```

How the `gauss` recency curve behaves in that request:
- Document published 0–7 days ago: multiplier = `1.0` (inside `offset`).
- Document published 97 days ago (`7d + 90d`): multiplier = `0.5` (`decay`).
- Document published 187 days ago: drops smoothly toward `0.0625` (Gaussian tail falls faster than `exp` beyond `scale`, while staying gentler right past `offset`).

### 4.5 Python Example: `function_score` and `random_score`

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("http://localhost:9200")

# Consistent randomized discovery feed using seed + unique field
feed = es.search(
    index="products",
    query={
        "function_score": {
            "query": {"term": {"in_stock": True}},
            "functions": [
                {
                    "random_score": {
                        "seed": "user-42-2026-12-25",
                        "field": "_seq_no",
                    }
                }
            ],
            "boost_mode": "replace",
        }
    },
    size=5,
)

for hit in feed["hits"]["hits"]:
    print(f"score={hit['_score']:.4f} sku={hit['_source']['sku']}")
```

---

## 5. Relevance Scoring: TF-IDF to BM25

### 5.1 Why Elasticsearch Replaced TF-IDF with BM25

Prior to Elasticsearch 5.0, Lucene used classical **TF-IDF** (Vector Space Model):

$$\text{TF-IDF}(t, d) = \sqrt{f(t, d)} \cdot \text{IDF}(t) \cdot \frac{1}{\sqrt{|d|}}$$

TF-IDF had two major weaknesses in real-world search:
1. **Insufficient Term Frequency saturation**: Even with `sqrt(f)`, a spammy document repeating `"laptop"` 100 times scores `10x` higher on TF than one mentioning `"laptop"` once — far too aggressive for natural relevance.
2. **Rigid length normalization**: `1 / sqrt(|d|)` penalized legitimate long documents (e.g., technical articles or detailed product descriptions) too harshly and offered no tuning knobs.

Since Elasticsearch 5.0 (and throughout 8.x), the default similarity algorithm is **Okapi BM25** (*Best Matching 25*), derived from the probabilistic relevance framework.

### 5.2 The BM25 Equation

For a query $Q$ containing terms $q_1, q_2, \dots, q_n$ and a document $D$:

$$\text{score}(D, Q) = \sum_{i=1}^{n} \text{IDF}(q_i) \cdot \frac{f(q_i, D) \cdot (k_1 + 1)}{f(q_i, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

Where:
- $f(q_i, D)$ = Term frequency (raw count of term $q_i$ inside field of document $D$).
- $|D|$ = Field length (number of tokens in document $D$'s field).
- $\text{avgdl}$ = Average field length across all documents in the shard (with local shard stats by default; or global with `search_type=dfs_query_then_fetch`).
- $N$ = Total number of documents containing a value for that field in the shard.
- $n(q_i)$ = Document frequency (number of documents containing term $q_i$).

Lucene's non-negative **IDF** formula:

$$\text{IDF}(q_i) = \ln\left(1 + \frac{N - n(q_i) + 0.5}{n(q_i) + 0.5}\right)$$

The leading `1 +` guarantees IDF never turns negative even when a term appears in more than half of all documents (unlike classical Robertson-Sparck Jones BM25).

### 5.3 Intuition Behind `k1` and `b`

#### Term Frequency Saturation: `k1` (default `1.2`)

`k1` controls how rapidly repeated occurrences of a term stop boosting the score. Notice the TF component approaches an upper asymptote of `k1 + 1` as $f \to \infty$ (assuming average doc length $|D| = \text{avgdl}$):

| Raw Term Count $f$ | `k1 = 0.0` (Boolean TF) | `k1 = 1.2` (ES default) | `k1 = 3.0` (Slow saturation) |
| --- | --- | --- | --- |
| 1 | 1.00 | 1.00 | 1.00 |
| 2 | 1.00 | 1.38 | 1.60 |
| 5 | 1.00 | 1.77 | 2.50 |
| 20 | 1.00 | 2.08 | 3.48 |
| 100 | 1.00 | 2.17 | 3.88 |
| Asymptote ($f \to \infty$) | 1.00 | 2.20 | 4.00 |

- **Lower `k1` (`0.0`–`0.8`)**: Good for short titles, tags, or catalogs where mentioning a word once vs. five times rarely matters.
- **Higher `k1` (`1.5`–`2.0`)**: Good for long legal/research documents where density of a concept genuinely signals focus.

#### Field Length Normalization: `b` (default `0.75`)

`b` (range `0.0` to `1.0`) controls how strongly field length relative to average length (`|D| / avgdl`) penalizes long documents and rewards short ones:

- **`b = 0.0`**: Disables length normalization completely. Useful for uniform-length fields or logs where document length carries zero relevance signal.
- **`b = 0.75`** (default): Strong normalization. A hit in a 5-word title counts much more than one buried in a 500-word description.
- **`b = 1.0`**: Full linear proportionality to document length.

### 5.4 Tuning Custom BM25 Per Field

You can define custom BM25 similarities in index settings (note: requires creating a new index or closing/reopening with care — plan mappings ahead):

```json
PUT /articles
{
  "settings": {
    "index": {
      "similarity": {
        "short_title_bm25": {
          "type": "BM25",
          "k1": 0.6,
          "b": 0.3
        },
        "long_body_bm25": {
          "type": "BM25",
          "k1": 1.6,
          "b": 0.75
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": { "type": "text", "similarity": "short_title_bm25" },
      "body": { "type": "text", "similarity": "long_body_bm25" }
    }
  }
}
```

### 5.5 Debugging Scores: `"explain": true`, `_explain`, and Named Queries

When a document ranks surprisingly high or low, never guess — inspect Lucene's exact math.

1. **`"explain": true`** inside `_search` returns the full score tree for every hit in the response (expensive; debug only, never enable in production).
2. **`_explain` API** inspects a single specific document against a query and tells you **why it matched or why it did not match**.
3. **Named queries (`_name`)** annotate clauses so hits report a `matched_queries` array without score-tree overhead.

```json
POST /products/_explain/prod-101
{
  "query": {
    "match": {
      "title": "wireless headphones"
    }
  }
}
```

A trimmed `_explain` response looks like:

```json
{
  "_index": "products",
  "_id": "prod-101",
  "matched": true,
  "explanation": {
    "value": 3.4125,
    "description": "sum of:",
    "details": [
      {
        "value": 1.9821,
        "description": "weight(title:wireless in 0) [PerFieldSimilarity], result of:",
        "details": [
          {
            "value": 1.9821,
            "description": "score(freq=1.0), computed as boost * idf * tf from:",
            "details": [
              { "value": 2.2, "description": "boost" },
              { "value": 1.3863, "description": "idf, computed as log(1 + (N - n + 0.5) / (n + 0.5))" },
              { "value": 0.6499, "description": "tf, computed as freq / (freq + k1 * (1 - b + b * dl / avgdl))" }
            ]
          }
        ]
      }
    ]
  }
}
```

Named queries let you debug which branches of a large `bool` query matched:

```json
POST /products/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title": { "query": "sony", "_name": "title_hit" } } },
        { "term": { "brand": { "value": "Sony", "_name": "brand_exact" } } }
      ]
    }
  }
}
```

Each hit includes `"matched_queries": ["title_hit", "brand_exact"]`.

---

## 6. Pagination, Sorting, and Highlighting

### 6.1 Why `from` + `size` Hits a Wall at 10,000

By default, Elasticsearch enforces `index.max_result_window = 10000` (if `from + size > 10000`, the request fails). This limit exists to protect your cluster from out-of-memory crashes.

Consider an index with **5 shards** and a request for `from: 9990, size: 10`:

```text
Request: from=9990, size=10
  -> Coordinator asks EACH of the 5 shards for its top (9990 + 10) = 10,000 docs
  -> Total docs sorted & serialized over network: 5 * 10,000 = 50,000 docs
  -> Coordinator sorts all 50,000 in heap, discards the first 49,990, returns 10
```

Cost grows as $O(\text{shards} \times (\text{from} + \text{size}))$ per page. Deep pages explode CPU, network, and JVM heap usage. Raising `max_result_window` blindly is a classic production outage trigger.

### 6.2 `search_after` + Point-in-Time (`_pit`)

For infinite scroll, mobile feeds, and deep stateless pagination, use **`search_after`** paired with a **Point-in-Time (`_pit`)** snapshot.

How it works:
1. Open a lightweight read-only snapshot (`_pit`) with a `keep_alive` TTL. This guarantees consistent ordering and zero skipped/duplicated rows even while documents are actively indexed, updated, or deleted.
2. Sort deterministically (e.g., `[{"created_at": "desc"}, {"_shard_doc": "asc"}]` — ES automatically appends `_shard_doc` as a tie-breaker with PIT when omitted, or you can specify a unique keyword field).
3. Fetch page 1 with `size: 100` (no `from`). Capture the `sort` array of the **last hit**.
4. Fetch page 2 passing `"search_after": last_hit_sort_values` and the updated `pit.id` returned by the previous response (PIT IDs can rotate during segment merges!).
5. Always close the PIT via `DELETE /_pit` when finished so merged segment files can be freed.

Each page only asks every shard for `size` documents ($O(\text{shards} \times \text{size})$), regardless of whether you are on page 1 or page 10,000!

#### Step 1: Open PIT

```json
POST /products/_pit?keep_alive=2m
```

#### Step 2: Fetch Page 1 (Note: no index name in URL when using `pit`)

```json
POST /_search
{
  "size": 100,
  "query": {
    "term": { "in_stock": true }
  },
  "pit": {
    "id": "46ToAwMDaWR5BXV1aWQy...",
    "keep_alive": "2m"
  },
  "sort": [
    { "price": "asc" },
    { "_shard_doc": "asc" }
  ]
}
```

#### Step 3: Fetch Page 2 using the last hit's `sort` values

```json
POST /_search
{
  "size": 100,
  "query": {
    "term": { "in_stock": true }
  },
  "pit": {
    "id": "46ToAwMDaWR5BXV1aWQy...",
    "keep_alive": "2m"
  },
  "sort": [
    { "price": "asc" },
    { "_shard_doc": "asc" }
  ],
  "search_after": [129.99, 412]
}
```

#### Step 4: Close PIT

```json
DELETE /_pit
{
  "id": "46ToAwMDaWR5BXV1aWQy..."
}
```

### 6.3 Legacy `scroll` API

The `scroll` API is officially **no longer recommended for deep pagination** (use `search_after` + `_pit` instead). It remains mainly for legacy batch export tools and internal reindexing tasks.

| Strategy | Max Depth | Snapshot Consistency | Server State Cost | Recommended Use |
| --- | --- | --- | --- | --- |
| `from` + `size` | 10,000 (default) | No (drift between pages) | None | Shallow UI pages (pages 1–50), jumping to arbitrary page numbers |
| `search_after` + `_pit` | Unlimited | Yes (via PIT) | Very low (keeps segment refs) | Real-time deep pagination, infinite scroll, large exports |
| `scroll` | Unlimited | Yes | High (holds search context + scroll cursor) | Legacy full-index batch dumps only |

### 6.4 Sorting Details (`unmapped_type`, `mode`, `missing`)

When you specify an explicit `sort`, Elasticsearch skips computing `_score` by default (unless you include `"_score"` in the sort array or set `"track_scores": true`).

Important options:
- **`unmapped_type`**: Prevents crashes across heterogeneous indices (e.g., `logs-*`) when one index does not yet have a field mapped.
- **`mode`**: Controls sort value selection for multi-valued array fields (`min`, `max`, `sum`, `avg`, `median`).
- **`missing`**: Places docs lacking the field `"_last"` (default) or `"_first"`.

```json
POST /products/_search
{
  "track_scores": true,
  "sort": [
    {
      "price": {
        "order": "asc",
        "mode": "min",
        "missing": "_last",
        "unmapped_type": "double"
      }
    },
    { "_score": "desc" }
  ]
}
```

### 6.5 Highlighting

Highlighting returns matching text snippets wrapped in tags (default `<em>...</em>`) so users see *why* a result matched.

| Highlighter | Requirement | Trade-off |
| --- | --- | --- |
| `unified` (default) | Works with standard postings; faster with `index_options: offsets` | Best general-purpose choice; accurate sentence/word boundary breaking via BreakIterator |
| `plain` | Re-analyzes document text at query time | Accurate for complex Lucene queries, slower on large fields |
| `fvh` (Fast Vector Highlighter) | Requires `"term_vector": "with_positions_offsets"` in mapping | Fastest on very large documents (>1 MB), uses extra disk space |

```json
POST /products/_search
{
  "query": {
    "match": { "description": "adaptive noise cancellation" }
  },
  "highlight": {
    "type": "unified",
    "pre_tags": ["<mark>"],
    "post_tags": ["</mark>"],
    "fragment_size": 120,
    "number_of_fragments": 2,
    "fields": {
      "title": { "number_of_fragments": 0 },
      "description": {}
    }
  }
}
```

Setting `number_of_fragments: 0` on `title` returns the entire highlighted title string rather than slicing it into fragments.

---

## 7. Vector and Hybrid Search (ES 8.x)

Keyword search (BM25) excels at exact terms, SKUs, error codes, and proper nouns, but struggles with synonyms and semantic intent (e.g., querying `"budget running footwear"` and missing a doc titled `"affordable marathon sneakers"`). **Dense vector search** solves the vocabulary mismatch problem by comparing learned embedding vectors in geometric space.

### 7.1 `dense_vector` Mapping and HNSW

In Elasticsearch 8.x, approximate k-nearest neighbor (kNN) search uses the **HNSW** (*Hierarchical Navigable Small World*) multi-layer proximity graph:
- **`dims`**: Vector dimensionality (e.g., `384`, `768`, `1536`, up to `4096` in ES 8.x).
- **`index: true`**: Builds an HNSW graph for fast approximate search (enabled by default in ES 8.11+).
- **`similarity`**: Distance metric used during indexing and search:
  - `cosine`: Measures angle between vectors (ignores magnitude).
  - `dot_product`: Fastest — requires **unit-normalized** vectors (equivalent to cosine when normalized).
  - `l2_norm`: Euclidean straight-line distance.
  - `max_inner_product`: Raw inner product without normalization requirement (ES 8.11+).
- **HNSW parameters (`index_options`)**:
  - `m` (default `16`): Max bidirectional edges per graph node. Higher `m` improves recall at the cost of RAM and index build time.
  - `ef_construction` (default `100`): Candidate queue size while inserting each vector. Higher values build a higher-quality graph (slower indexing, better search recall, no extra query latency).
  - Quantization (`int8_hnsw`, default in ES 8.14+ for `index_options.type`) reduces vector memory footprint by ~4x with minimal recall loss.

### 7.2 kNN Search with Pre-Filtering

Elasticsearch executes the `filter` inside the top-level `knn` object **during** HNSW graph traversal (pre-filtering), not after retrieving the top `k`. This prevents the post-filtering disaster where a strict filter throws away all 10 retrieved neighbors and returns 0 results.

- `k`: Final number of nearest neighbors to return per shard (and overall).
- `num_candidates`: Number of candidate vectors explored per shard before pruning to `k`. Must be `>= k`. Higher values raise recall at higher CPU latency.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.12, 0.85, 0.31, 0.04],
    "k": 10,
    "num_candidates": 100,
    "filter": {
      "bool": {
        "filter": [
          { "term": { "in_stock": true } },
          { "range": { "price": { "lte": 300 } } }
        ]
      }
    }
  },
  "_source": ["sku", "title", "price"]
}
```

### 7.3 Hybrid Search with Reciprocal Rank Fusion (RRF)

Combining BM25 scores (unbounded positive floats like `14.7`) with cosine similarity scores (bounded in `[0.0, 1.0]`) by naive addition fails because BM25 dominates. **Reciprocal Rank Fusion (RRF)** solves this cleanly by ignoring raw score scales and combining **ordinal ranks** from each retriever:

$$\text{RRF\_score}(d) = \sum_{r \in \text{retrievers}} \frac{1}{\text{rank\_constant} + \text{rank}_r(d)}$$

- `rank_constant` ($k$, default `60`): Smooths the influence of top ranks so a document ranked #1 in one list and #50 in another balances smoothly against a document ranked #5 in both.
- `window_size`: How many top hits each retriever contributes before fusion (must be `>= from + size`).

In Elasticsearch 8.8+, you can express hybrid search directly with `rank: { rrf: {} }` (note: built-in `rank.rrf` / ES 8.14+ `retriever.rrf` requires an Enterprise license or Elastic Cloud trial; on free Basic self-managed clusters, you can run both queries and fuse ranks in ~10 lines of Python, shown in Section 8):

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "lightweight marathon shoes" } }
      ],
      "filter": [
        { "term": { "in_stock": true } }
      ]
    }
  },
  "knn": {
    "field": "embedding",
    "query_vector": [0.42, 0.19, 0.77, 0.11],
    "k": 50,
    "num_candidates": 200,
    "filter": { "term": { "in_stock": true } }
  },
  "rank": {
    "rrf": {
      "window_size": 100,
      "rank_constant": 60
    }
  },
  "size": 10
}
```

#### Worked RRF Calculation

Suppose `rank_constant = 60`:

| Document | BM25 Rank | Vector kNN Rank | RRF Score Calculation | Total RRF |
| --- | --- | --- | --- | --- |
| Doc A (balanced match) | 2 | 3 | `1/62 + 1/63` | `0.03200` |
| Doc B (exact keyword only) | 1 | Not in top 100 | `1/61 + 0` | `0.01639` |
| Doc C (semantic only) | Not in top 100 | 1 | `0 + 1/61` | `0.01639` |

Doc A rises to #1 because both lexical and semantic signals agree, while Doc B and Doc C still surface safely even if one retriever completely missed them.

---

## 8. End-to-End Python Search Pipeline

The following runnable script creates the `products` index, indexes sample records with 4D embeddings, executes a scored + filtered + highlighted query, demonstrates `_explain`, runs a stateless PIT + `search_after` loop, and shows a license-free client-side RRF hybrid search helper.

```python
from collections import defaultdict
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

es = Elasticsearch("http://localhost:9200")
INDEX = "products_demo"

# 1. Recreate index with explicit mapping and custom BM25
if es.indices.exists(index=INDEX):
    es.indices.delete(index=INDEX)

es.indices.create(
    index=INDEX,
    settings={
        "number_of_shards": 1,
        "number_of_replicas": 0,
        "index": {
            "similarity": {
                "title_bm25": {"type": "BM25", "k1": 0.8, "b": 0.4}
            }
        },
    },
    mappings={
        "properties": {
            "sku": {"type": "keyword"},
            "title": {
                "type": "text",
                "similarity": "title_bm25",
                "fields": {"raw": {"type": "keyword"}},
            },
            "description": {"type": "text"},
            "brand": {"type": "keyword"},
            "price": {"type": "double"},
            "popularity": {"type": "integer"},
            "in_stock": {"type": "boolean"},
            "created_at": {"type": "date"},
            "embedding": {
                "type": "dense_vector",
                "dims": 4,
                "index": True,
                "similarity": "cosine",
            },
        }
    },
)

# 2. Index sample documents
docs = [
    {
        "_id": "1",
        "sku": "AUD-001",
        "title": "Sony WH-1000XM5 Wireless Noise Cancelling Headphones",
        "description": "Industry leading active noise cancellation and 30 hour battery.",
        "brand": "Sony",
        "price": 349.99,
        "popularity": 950,
        "in_stock": True,
        "created_at": "2026-12-10T10:00:00Z",
        "embedding": [0.91, 0.84, 0.12, 0.05],
    },
    {
        "_id": "2",
        "sku": "AUD-002",
        "title": "Bose QuietComfort Ultra Bluetooth Headset",
        "description": "Immersive spatial audio with premium quiet listening comfort.",
        "brand": "Bose",
        "price": 379.00,
        "popularity": 720,
        "in_stock": True,
        "created_at": "2026-11-15T10:00:00Z",
        "embedding": [0.89, 0.81, 0.15, 0.08],
    },
    {
        "_id": "3",
        "sku": "AUD-003",
        "title": "Studio Wired Reference Headphones",
        "description": "Flat response wired monitoring headphones for mixing engineers.",
        "brand": "AudioTech",
        "price": 149.00,
        "popularity": 300,
        "in_stock": True,
        "created_at": "2025-05-01T10:00:00Z",
        "embedding": [0.60, 0.25, 0.72, 0.10],
    },
    {
        "_id": "4",
        "sku": "RUN-001",
        "title": "Featherlight Marathon Running Sneakers",
        "description": "Responsive foam cushioning built for long distance road races.",
        "brand": "StridePro",
        "price": 165.00,
        "popularity": 540,
        "in_stock": True,
        "created_at": "2026-12-01T10:00:00Z",
        "embedding": [0.05, 0.10, 0.88, 0.94],
    },
]

bulk(es, [{"_index": INDEX, "_id": d["_id"], "_source": {k: v for k, v in d.items() if k != "_id"}} for d in docs])
es.indices.refresh(index=INDEX)

# 3. Query Context + Filter Context + Highlighting + Named Queries
res = es.search(
    index=INDEX,
    query={
        "bool": {
            "must": [
                {
                    "multi_match": {
                        "query": "wireless quiet audio",
                        "fields": ["title^3", "description"],
                        "type": "best_fields",
                        "tie_breaker": 0.3,
                        "_name": "text_match",
                    }
                }
            ],
            "filter": [
                {"term": {"in_stock": True}},
                {"range": {"price": {"lte": 400}}},
            ],
        }
    },
    highlight={
        "pre_tags": ["<mark>"],
        "post_tags": ["</mark>"],
        "fields": {"title": {"number_of_fragments": 0}, "description": {}},
    },
)
print("=== Filtered Full-Text Results ===")
for hit in res["hits"]["hits"]:
    print(hit["_id"], round(hit["_score"], 3), hit["matched_queries"], hit.get("highlight"))

# 4. Explain single document score
explanation = es.explain(
    index=INDEX,
    id="1",
    query={"match": {"title": "wireless headphones"}},
)
print("\n=== Explain doc 1 ===")
print("matched:", explanation["matched"], "score:", round(explanation["explanation"]["value"], 4))

# 5. Deep pagination via PIT + search_after
pit_id = es.open_point_in_time(index=INDEX, keep_alive="1m")["id"]
try:
    search_after = None
    print("\n=== PIT + search_after Pagination (page size 2) ===")
    while True:
        kwargs = {
            "size": 2,
            "pit": {"id": pit_id, "keep_alive": "1m"},
            "query": {"term": {"in_stock": True}},
            "sort": [{"price": "asc"}, {"_shard_doc": "asc"}],
            "_source": ["sku", "price"],
        }
        if search_after is not None:
            kwargs["search_after"] = search_after
        page = es.search(**kwargs)
        pit_id = page.get("pit_id", pit_id)
        hits = page["hits"]["hits"]
        if not hits:
            break
        print([(h["_source"]["sku"], h["_source"]["price"]) for h in hits])
        search_after = hits[-1]["sort"]
finally:
    es.close_point_in_time(id=pit_id)

# 6. Hybrid Search via client-side Reciprocal Rank Fusion (works on Basic license)
def hybrid_rrf(query_text, query_vector, k=50, rank_constant=60):
    bm25_hits = es.search(
        index=INDEX,
        query={"bool": {"must": [{"match": {"title": query_text}}], "filter": [{"term": {"in_stock": True}}]}},
        size=k,
        _source=["sku", "title"],
    )["hits"]["hits"]

    knn_hits = es.search(
        index=INDEX,
        knn={
            "field": "embedding",
            "query_vector": query_vector,
            "k": k,
            "num_candidates": k * 2,
            "filter": {"term": {"in_stock": True}},
        },
        size=k,
        _source=["sku", "title"],
    )["hits"]["hits"]

    scores = defaultdict(float)
    sources = {}
    for rank, hit in enumerate(bm25_hits, start=1):
        scores[hit["_id"]] += 1.0 / (rank_constant + rank)
        sources[hit["_id"]] = hit["_source"]
    for rank, hit in enumerate(knn_hits, start=1):
        scores[hit["_id"]] += 1.0 / (rank_constant + rank)
        sources[hit["_id"]] = hit["_source"]

    ranked = sorted(scores.items(), key=lambda item: item[1], reverse=True)
    return [(doc_id, round(score, 5), sources[doc_id]["title"]) for doc_id, score in ranked]

print("\n=== Hybrid RRF Results ===")
for row in hybrid_rrf("wireless headset", [0.88, 0.80, 0.14, 0.06]):
    print(row)
```

---

## 9. Summary and Key Takeaways

- Put exact filters, ranges, booleans, and existence checks in `bool.filter` or `bool.must_not` to skip scoring and leverage Lucene's Roaring Bitmap cache. Round `now` in date math (`now-7d/d`) so cache keys stay stable.
- Use full-text queries (`match`, `match_phrase`, `multi_match`, `simple_query_string`) for analyzed `text` fields; use term-level queries (`term`, `terms`, `range`, `exists`, `prefix`, `wildcard`, `fuzzy`) for unanalyzed `keyword`/numeric/date fields.
- Inside `bool`, `should` becomes optional (`minimum_should_match: 0`) whenever `must` or `filter` is present. Explicitly set `"minimum_should_match": 1` when you require at least one `should` match alongside filters.
- BM25 bounds Term Frequency growth via `k1` (default `1.2`) and normalizes field length via `b` (default `0.75`). Always verify unexpected rankings with `_explain` or named queries instead of guessing.
- Never push `from` + `size` past 10,000 for deep browsing; use stateless `search_after` with `_pit` (remembering to close the PIT).
- Pair lexical BM25 with `dense_vector` HNSW kNN search via Reciprocal Rank Fusion (RRF) for resilient hybrid retrieval that captures both exact identifiers and semantic meaning.
