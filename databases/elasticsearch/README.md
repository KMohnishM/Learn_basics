# Elasticsearch

A structured, hands-on curriculum covering Elasticsearch internals, mappings and text analysis, Query DSL and relevance scoring, aggregations and data modeling, and production operations with ILM and the ELK Stack. Every module includes a deep-dive `README.md`, a 15-question `QnA.md`, and a compact `CHEATSHEET.md`.

## Module Map

| Module | Topic | Core Focus |
| --- | --- | --- |
| [01_architecture_and_inverted_index](./01_architecture_and_inverted_index/) | Architecture and Inverted Index | Nodes, shards, segments, translog, distributed write/read flow, inverted index |
| [02_mappings_and_text_analysis](./02_mappings_and_text_analysis/) | Mappings and Text Analysis | Field types, dynamic vs explicit mapping, analyzers, tokenizers, normalizers |
| [03_query_dsl_and_relevance_scoring](./03_query_dsl_and_relevance_scoring/) | Query DSL and Relevance Scoring | Full-text vs term queries, `bool` context, BM25 tuning, highlighting, pagination |
| [04_aggregations_and_data_modeling](./04_aggregations_and_data_modeling/) | Aggregations and Data Modeling | Metric/bucket/pipeline aggregations, `doc_values`, `nested`, `join`, denormalization |
| [05_operations_ilm_and_elk_stack](./05_operations_ilm_and_elk_stack/) | Operations, ILM, and the ELK Stack | ILM & Data Streams, ingest pipelines, JVM/shard tuning, snapshots/SLM, ELK, runbook |

## Recommended Study Order

```text
01 Architecture & Inverted Index
        |
        v
02 Mappings & Text Analysis
        |
        v
03 Query DSL & Relevance Scoring
        |
        v
04 Aggregations & Data Modeling
        |
        v
05 Operations, ILM & the ELK Stack
```

Follow the modules sequentially: understanding shards and segments (01) explains why explicit mappings (02) and doc values (04) behave the way they do, and how ILM, tuning, and troubleshooting (05) keep clusters healthy in production. Within each module, read `README.md` while executing snippets live, test recall with `QnA.md`, and keep `CHEATSHEET.md` open as a quick reference.

## Prerequisites

- **Docker and Docker Compose** (recommended for running a local single-node or multi-node Elasticsearch 8.x + Kibana stack)
- **`curl` + `jq`** or **Kibana Dev Tools** (for running REST API commands and inspecting JSON responses)
- **Python 3.10+** with **`elasticsearch>=8.0`** (for scripted bulk indexing and client-side examples)
- Basic familiarity with **JSON**, **HTTP/REST APIs**, and **command-line tooling**
