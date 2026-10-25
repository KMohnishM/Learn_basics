# Module 3 Q&A: Query DSL and Relevance Scoring

## 1. Explain Query Context vs Filter Context and why Filter Context is faster.

Query Context asks "how well does this document match?" and computes a floating-point relevance `_score` using BM25 (or another similarity algorithm). Clauses inside top-level `query`, `bool.must`, and `bool.should` execute in Query Context. Because `_score` depends on dynamic corpus statistics, field lengths, boosts, and sibling clauses, Query Context results cannot be cached as reusable bitsets.

Filter Context asks a strict binary yes/no question: "does this document match this predicate?" Clauses placed inside `bool.filter`, `bool.must_not`, `constant_score.filter`, and `knn.filter` execute in Filter Context. Lucene skips all BM25 math, norms loading, and floating-point score accumulation, saving substantial CPU cycles.

Even more importantly, frequently reused Filter Context clauses are eligible for Lucene's **node-level Query Cache** (Filter Cache). On immutable segments that meet size and frequency thresholds, Elasticsearch stores matching document IDs as compressed **Roaring Bitmaps**. Subsequent searches intersect cached bitsets via fast CPU bitwise `AND`/`OR` operations instead of scanning inverted-index posting lists. Note: avoid unrounded `now` in date `range` filters (use `now-7d/d` instead of `now-7d`), because millisecond drift breaks cache reuse.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must": [{ "match": { "title": "wireless headphones" } }],
      "filter": [
        { "term": { "in_stock": true } },
        { "range": { "created_at": { "gte": "now-7d/d" } } }
      ],
      "must_not": [{ "term": { "category": "refurbished" } }]
    }
  }
}
```

---

## 2. Why does a `term` query often return 0 results when run against a `text` field with uppercase letters?

A `term` query is a **term-level (unanalyzed)** query: it takes the exact string literal you send and looks it up verbatim inside the field's inverted index term dictionary. It never runs an analyzer over the search value.

By contrast, when a document is indexed into a `text` field using the default `standard` analyzer, Elasticsearch tokenizes the text on whitespace/punctuation and applies the `lowercase` token filter. For example, `"Sony Headphones"` is indexed as two lowercase terms: `sony` and `headphones`.

If you execute `{"term": {"title": "Sony"}}`, Lucene searches the term dictionary for `"Sony"` with an uppercase `S`. Because only `"sony"` exists in the index, the query returns **0 hits**. Similarly, `"Sony Headphones"` fails because no single indexed token contains a space. To fix this, either use a full-text `match` query (which analyzes the query string to match index-time analysis) or run `term` against a `.raw` / `keyword` sub-field that preserves exact original casing.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "should": [
        { "match": { "title": "Sony" } },
        { "term": { "title.raw": "Sony Headphones" } }
      ]
    }
  }
}
```

---

## 3. Explain the BM25 scoring algorithm — what do `k1` and `b` control?

Okapi BM25 is Elasticsearch's default probabilistic relevance ranking model, replacing classical TF-IDF since ES 5.0. It combines three signals per query term: **Inverse Document Frequency (IDF)** (rare terms score higher), **Term Frequency (TF) with saturation**, and **Field Length Normalization**.

The score formula per term $q_i$ in document $D$ is:

`IDF(q_i) * (f * (k1 + 1)) / (f + k1 * (1 - b + b * |D| / avgdl))`

where `f` is raw term frequency, `|D|` is field token length, and `avgdl` is the average field length across the shard.

- **`k1` (default `1.2`)** controls **term frequency saturation**. As `f` grows large, the TF multiplier asymptotes to `k1 + 1` instead of growing without bound. At `k1 = 0`, frequency is binary (1 occurrence equals 100 occurrences). Lower values (e.g., `0.6`) fit short titles/product names; higher values (e.g., `1.8`) fit long technical prose where repetition truly signals topical focus.
- **`b` (default `0.75`, range `0.0–1.0`)** controls **field length normalization**. At `b = 0.0`, length is ignored completely. At `b = 1.0`, TF is scaled strictly in proportion to `|D| / avgdl`. Lower `b` when short vs. long fields should compete evenly; keep `b` around `0.75` when matching a keyword in a short title should outrank burying it in a huge essay.

```json
PUT /docs_custom_bm25
{
  "settings": {
    "index": {
      "similarity": {
        "tuned_title": { "type": "BM25", "k1": 0.6, "b": 0.3 }
      }
    }
  },
  "mappings": {
    "properties": {
      "title": { "type": "text", "similarity": "tuned_title" }
    }
  }
}
```

---

## 4. How does `minimum_should_match` behave inside a `bool` query when `must` or `filter` is also present?

Inside a `bool` query, the default value of `minimum_should_match` depends on whether `must` or `filter` clauses exist at the **same nesting level**:

1. **No `must` and no `filter`**: `minimum_should_match` defaults to `1`. A document must satisfy at least one `should` clause to be returned. (Note: the presence of `must_not` alone does **not** override this default — `minimum_should_match` stays `1`.)
2. **At least one `must` or `filter` present**: `minimum_should_match` defaults to `0`. Every `should` clause becomes purely optional and only contributes to `_score` when it matches.

This is a frequent source of subtle bugs when developers add a `filter` (like `in_stock: true`) to a `bool` query containing `should` clauses and suddenly see unrelated in-stock records returned. Always explicitly set `"minimum_should_match": 1` (or a percentage like `"75%"` or conditional spec like `"2<75%"`) whenever you require `should` clauses to act as mandatory matching criteria alongside `must` or `filter`.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [{ "term": { "in_stock": true } }],
      "should": [
        { "term": { "tags": "sale" } },
        { "term": { "tags": "clearance" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

---

## 5. Compare `multi_match` types: `best_fields`, `most_fields`, and `cross_fields`.

`multi_match` searches across multiple fields, and its `type` selects how Lucene combines per-field matches:

- **`best_fields` (default)**: Wraps per-field queries inside a `dis_max` query. The document's score equals the **single highest-scoring field**, plus `tie_breaker * sum(other matching fields)`. Ideal when a user's query intent should live primarily in one field (e.g., `title^3` or `description`) so noisy matches across minor fields do not additively outweigh a direct title hit.
- **`most_fields`**: Wraps per-field queries in `bool.should` and **sums** the scores of all matching fields. Best when querying multiple differently analyzed sub-fields representing the **same logical attribute** (e.g., `title`, `title.english`, `title.edge_ngram`), so documents satisfying more representations rank highest.
- **`cross_fields`**: Takes a **term-centric** approach, treating multiple fields that share the same analyzer as if they were one merged virtual field and blending their IDF statistics. Essential for structured entities split across columns (such as `first_name` + `last_name` or `city` + `street`). With `operator: "and"`, `best_fields` fails when `"john"` is in `first_name` and `"doe"` is in `last_name`, while `cross_fields` succeeds cleanly.

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("http://localhost:9200")
res = es.search(
    index="users",
    query={
        "multi_match": {
            "query": "john doe",
            "type": "cross_fields",
            "fields": ["first_name", "last_name"],
            "operator": "and",
        }
    },
)
```

---

## 6. Why is deep pagination with `from` and `size` dangerous, and how does `search_after` + PIT solve it?

With `from` + `size`, Elasticsearch has no persistent cursor. Each shard must collect, score, and sort `from + size` documents locally and send them over the network to the coordinating node. The coordinator then merges and sorts `shards * (from + size)` candidates in JVM heap memory only to discard the first `from` documents. At 5 shards and `from=9990, size=10`, every single page request processes `50,000` hits! This $O(\text{shards} \times (\text{from} + \text{size}))$ blowup exhausts CPU, GC, and network, which is why Elasticsearch enforces `index.max_result_window = 10000` by default.

`search_after` paired with **Point-in-Time (`_pit`)** solves both performance and consistency:
- **`search_after`** accepts the `sort` values of the previous page's final hit as a stateless lower bound, so every shard only retrieves `size` hits ($O(\text{shards} \times \text{size})$) regardless of depth.
- **`_pit`** pins a lightweight read-only snapshot of segments so active writes, updates, or merges never skip or duplicate rows between pages. Always pass a deterministic tie-breaker sort (like `_shard_doc`) and call `DELETE /_pit` when done so old segments can be reclaimed.

```python
pit_id = es.open_point_in_time(index="products", keep_alive="2m")["id"]
try:
    search_after = None
    while True:
        params = {
            "size": 100,
            "pit": {"id": pit_id, "keep_alive": "2m"},
            "sort": [{"created_at": "desc"}, {"_shard_doc": "asc"}],
        }
        if search_after:
            params["search_after"] = search_after
        resp = es.search(**params)
        pit_id = resp.get("pit_id", pit_id)
        hits = resp["hits"]["hits"]
        if not hits:
            break
        search_after = hits[-1]["sort"]
finally:
    es.close_point_in_time(id=pit_id)
```

---

## 7. How does `match_phrase` with `slop` work?

During indexing, Lucene stores not just which documents contain a token, but also the exact integer **token position** inside the field (e.g., `"quick brown fox jumps"` maps to `quick:0, brown:1, fox:2, jumps:3`). A `match_phrase` query with `slop: 0` requires every analyzed query term to exist at exact consecutive positions (`+1` apart) in the exact query sequence.

The `slop` parameter defines the maximum number of **single-position edits (moves)** allowed to rearrange the indexed terms to satisfy the query phrase:
- Searching `"quick fox"` against `"quick brown fox"` matches with `slop: 1` (one step moves `fox` from position 2 to 1).
- Reversing words costs extra: searching `"fox quick"` against `"quick fox"` requires `slop: 2` (move `fox` left onto `quick`, then one more step past it).
- Stopwords removed during indexing still leave **position gaps** if `enable_position_increments` is true, so matching across an omitted stopword naturally consumes 1 slop unless the query analyzer uses the same stopword filter.

Documents matching closer to the exact phrase (`0` moves) still score higher than documents requiring the full `slop` budget, because Lucene weights phrase matches inversely by edit distance (`1 / (distance + 1)`).

```json
POST /products/_search
{
  "query": {
    "match_phrase": {
      "description": {
        "query": "noise headphones",
        "slop": 2
      }
    }
  }
}
```

---

## 8. Explain `function_score` with a `gauss` decay function for boosting recent documents.

`function_score` wraps an inner query and adjusts its BM25 `_score` with custom scoring signals such as popularity, geolocation, or recency. The `gauss` decay function applies a smooth bell-curve multiplier between `0.0` and `1.0` based on how far a field value lies from an ideal `origin`.

It accepts four key parameters:
- **`origin`**: Reference point scoring `1.0` (e.g., `"now"` for recency).
- **`offset`**: Flat plateau radius around `origin` where documents suffer zero decay (still `1.0`).
- **`scale`**: Distance past `offset` at which the multiplier falls exactly to `decay`.
- **`decay`**: Multiplier value reached at `origin +/- (offset + scale)` (default `0.5`).

Unlike `linear` (which drops to zero abruptly) or `exp` (which drops sharply right after `offset`), `gauss` stays relatively flat near the plateau, descends smoothly through `scale`, and trails off steeply for very stale items. Set `boost_mode: "multiply"` (default) to preserve text relevance while gently prioritizing newer content.

```json
POST /articles/_search
{
  "query": {
    "function_score": {
      "query": { "match": { "title": "kubernetes security" } },
      "functions": [
        {
          "gauss": {
            "published_at": {
              "origin": "now",
              "offset": "7d",
              "scale": "30d",
              "decay": 0.5
            }
          }
        }
      ],
      "boost_mode": "multiply"
    }
  }
}
```

---

## 9. How does `boosting` query differ from `must_not` in a `bool` query?

Both clauses evaluate a negative condition, but their effect on result membership is fundamentally different:

- **`bool.must_not`** executes in Filter Context and **completely excludes** matching documents from the result set. A document matching `must_not` will never appear in `hits`, even if nothing else matches.
- **`boosting`** keeps documents matching the `negative` clause inside the result set, but **demotes their relevance** by multiplying their `positive` score by `negative_boost` (a float strictly between `0.0` and `1.0`).

Use `must_not` for hard business rules and access control (e.g., deleted records, banned tenants, out-of-region products). Use `boosting` for soft penalties where hiding results would degrade UX (e.g., pushing refurbished, older-generation, or low-stock products to the bottom of search results while still showing them if a user searches narrowly enough).

```json
POST /products/_search
{
  "query": {
    "boosting": {
      "positive": { "match": { "title": "macbook pro" } },
      "negative": {
        "bool": {
          "should": [
            { "term": { "tags": "refurbished" } },
            { "term": { "in_stock": false } }
          ]
        }
      },
      "negative_boost": 0.2
    }
  }
}
```

---

## 10. What is the `_explain` API and how do you use it to debug unexpected search rankings?

The `_explain` API (`POST /<index>/_explain/<doc_id>`) evaluates a query against a **single specific document** and returns a verbose JSON breakdown tree showing:
1. `"matched": true|false` — whether the document qualifies at all.
2. Exact leaf-level math for every matched BM25 term (`boost`, `idf`, `N`, `n`, `freq`, `dl`, `avgdl`, `k1`, `b`).
3. Every compound operation (`sum of`, `max of`, `product of`, `function_score` weights) and the exact failure reason when a document fails to match (e.g., `"no matching term"` or `"filter failed"`).

Unlike setting `"explain": true` inside `_search` (which serializes score trees for every hit in the page and only covers documents that *matched*), `_explain` works on **non-matching** documents too — making it indispensable when debugging "why did document X disappear?" or "why did doc B outrank doc A?". Never enable `"explain": true` on production traffic because tree generation adds significant CPU and payload overhead.

```python
from elasticsearch import Elasticsearch

es = Elasticsearch("http://localhost:9200")

debug = es.explain(
    index="products",
    id="prod-42",
    query={"match": {"title": "wireless noise cancelling"}},
)
print("Matched:", debug["matched"])
print("Explanation:", debug["explanation"])
```

---

## 11. How does `knn` vector search work in Elasticsearch 8.x (`dense_vector` + HNSW)?

Elasticsearch 8.x stores embedding arrays in `dense_vector` fields (configured with fixed `dims`, `index: true`, and `similarity`: `cosine`, `dot_product`, `l2_norm`, or `max_inner_product`). Rather than computing brute-force distances against millions of documents at query time, Elasticsearch indexes vectors into an **HNSW (Hierarchical Navigable Small World)** multi-layer proximity graph.

Upper HNSW layers contain sparse long-range links for fast coarse jumps across vector space, while lower layers contain dense local edges for fine-grained convergence. Tuning parameters control the speed/recall trade-off:
- **`m`** (index-time, default `16`): Max links per node (higher boosts recall and RAM usage).
- **`ef_construction`** (index-time, default `100`): Candidate list size while building the graph (higher slows indexing, improves recall).
- **`num_candidates`** (query-time, must be `>= k`): Candidates explored per shard before pruning to top `k`.

Crucially, `knn.filter` applies **pre-filtering** during graph traversal (not after picking top `k`), preventing sparse filters from wiping out all returned hits.

```json
POST /products/_search
{
  "knn": {
    "field": "embedding",
    "query_vector": [0.18, 0.72, 0.44, 0.09],
    "k": 10,
    "num_candidates": 100,
    "filter": { "term": { "category": "audio" } }
  }
}
```

---

## 12. What is Hybrid Search with Reciprocal Rank Fusion (RRF) and why does it beat pure BM25 or pure vector search?

Pure BM25 (lexical) excels at exact identifiers, rare product SKUs, acronyms, and brand names, but misses paraphrases and conceptual queries (e.g., `"budget laptop for coding"` vs. `"affordable developer notebook"`). Pure kNN vector search (semantic) understands intent and synonyms, but often fails on exact error codes, numbers, and out-of-vocabulary proper nouns.

**Hybrid Search** executes both retrievers and merges their rankings using **Reciprocal Rank Fusion (RRF)**. Raw BM25 scores (unbounded, e.g., `0.4` to `35.0`) and cosine similarity scores (bounded `0.0` to `1.0`) live on incompatible scales, so adding them directly lets BM25 dominate. RRF solves this by discarding raw magnitudes and scoring solely by ordinal rank:

`RRF(d) = sum(1 / (rank_constant + rank_r(d)))`

With default `rank_constant = 60`, documents appearing near the top of **both** lists jump to the very top, while unique exact-match or semantic-only gems remain reachable. In ES 8.8+, `rank: { rrf: {} }` (Enterprise license; `retriever.rrf` in 8.14+) runs RRF server-side; on Basic licenses, fusing the two top-K lists in Python achieves identical math.

```json
POST /products/_search
{
  "query": { "match": { "title": "affordable developer notebook" } },
  "knn": {
    "field": "embedding",
    "query_vector": [0.22, 0.65, 0.51, 0.14],
    "k": 50,
    "num_candidates": 150
  },
  "rank": {
    "rrf": { "window_size": 100, "rank_constant": 60 }
  },
  "size": 10
}
```

---

## 13. Explain `fuzziness: "AUTO"` and `prefix_length` in fuzzy matching.

Fuzzy matching tolerates typos using **Damerau-Levenshtein edit distance**, counting single-character insertions, deletions, substitutions, and adjacent character transpositions (each transposition counts as `1` edit when `transpositions: true`, the default).

Setting `fuzziness: "AUTO"` dynamically picks the allowed edit distance based on the length of each term:
- **0–2 characters**: `0` edits (prevents short terms like `"go"` or `"is"` from expanding into unrelated words).
- **3–5 characters**: `1` edit (e.g., `"phne"` matches `"phone"`).
- **> 5 characters**: `2` edits (e.g., `"headphns"` matches `"headphones"`).

You can override thresholds with `"AUTO:low,high"` (e.g., `"AUTO:4,8"`). Because generating fuzzy automaton expansions over an entire term dictionary is expensive, **`prefix_length`** (e.g., `1` or `2`) requires the leading N characters to match verbatim. Locking just the first character typically cuts term expansion volume by over 90%, dramatically improving latency and precision (most human typos happen after the first letter). Pair with `max_expansions` (default `50`) to cap worst-case CPU cost.

```json
POST /products/_search
{
  "query": {
    "match": {
      "title": {
        "query": "headphnes wireless",
        "fuzziness": "AUTO",
        "prefix_length": 2,
        "max_expansions": 50
      }
    }
  }
}
```

---

## 14. What is the difference between `query_string` and `simple_query_string` for user-facing search boxes?

Both queries parse structured search operators (`+`, `-`, quotes, wildcards), but they target very different trust boundaries:

- **`query_string`** exposes the full Lucene parser, including field targeting (`secret_field:value`), leading wildcards, regexes, and range expressions. If a user types malformed syntax such as an unmatched quote (`"wireless`) or stray parenthesis (`audio(`), Elasticsearch throws a **400 `query_shard_exception`** error. Worse, exposing `query_string` to untrusted input lets users probe unintended fields or trigger expensive regex/wildcard scans (DoS risk).
- **`simple_query_string`** is purpose-built for public search bars. It **never throws syntax errors** on malformed input (invalid operators are treated as literal text or skipped), **disables field-override syntax**, and lets you explicitly allowlist operators via the `flags` parameter (such as `AND|OR|NOT|PHRASE|SLOP`).

Rule of thumb: use `query_string` strictly in authenticated internal ops dashboards (like Kibana power-user queries); use `simple_query_string` (or `match` / `multi_match`) for customer-facing search inputs.

```json
POST /products/_search
{
  "query": {
    "simple_query_string": {
      "query": "\"noise cancelling +wireless -used (broken",
      "fields": ["title^3", "description"],
      "default_operator": "and",
      "flags": "AND|OR|NOT|PHRASE|PREFIX"
    }
  }
}
```

---

## 15. How do date math expressions like `now-1h/h` work in `range` queries?

Date math lets you express dynamic time windows relative to `now` (current UTC time) or an anchored timestamp (using `||`, such as `"2026-06-15||-7d/d"`). Units include `y` (years), `M` (months), `w` (weeks), `d` (days), `h`/`H` (hours), `m` (minutes), and `s` (seconds).

The `/<unit>` suffix performs **boundary rounding**, and its direction depends on whether it appears in an inclusive/exclusive lower or upper bound:
- With `gte` / `gt`, `/h` rounds **down** to the start of the hour (`HH:00:00.000`).
- With `lte`, `/h` rounds **up** to the end of the hour (`HH:59:59.999`).
- With `lt`, `/h` rounds **down** to the start of the hour (so `"lt": "now/h"` cleanly excludes the partial current hour).

For example, if `now` is `2026-12-25T14:37:22Z`, then `"now-1h/h"` resolves to `13:00:00.000Z` when used in `gte`, capturing the entire previous hour. Rounding is also critical for **Filter Cache performance**: an unrounded `"now-1h"` changes every millisecond and misses the bitset cache on every request, whereas `"now-1h/h"` stays identical for 60 full minutes.

```json
POST /events/_search
{
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "timestamp": {
              "gte": "now-1h/h",
              "lt": "now/h"
            }
          }
        }
      ]
    }
  }
}
```
