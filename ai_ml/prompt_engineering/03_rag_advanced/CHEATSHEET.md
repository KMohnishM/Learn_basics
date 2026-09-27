# Module 3: Advanced RAG Cheatsheet

## Advanced Chunking Strategies Decision Matrix

| Strategy | When to Use | Pros | Cons |
| :--- | :--- | :--- | :--- |
| Naive Fixed-Size | Quick prototyping | Extremely fast, zero parsing logic | Breaks semantic boundaries |
| Recursive Character | General purpose documents | Balances size and sentence integrity | Doesn't respect complex structures |
| Semantic Chunking | High-density semantic texts | Chunks by meaning, excellent coherence | Computationally expensive (embeddings) |
| Parent-Document | Detailed contextual retrieval | Precise search, full LLM context | Requires complex mapping |
| AST/Document-Specific | Codebases, Markdown, HTML | Respects syntactical structure | Hard to implement |

## Hybrid Search & RRF Formula Reference

**Hybrid Search** combines two disparate retrieval methods to maximize recall:
1. **Dense Retrieval** (Semantic Vector Search)
2. **Sparse Retrieval** (BM25 Lexical Keyword Search)

**Reciprocal Rank Fusion (RRF)**:
A non-parametric method to combine ranked lists without needing normalized scores.

Formula:
$$ RRF(d) = \sum_{m \in M} \frac{1}{k + r_m(d)} $$

*   $d$: The document being scored.
*   $M$: The set of retrieval methods (e.g., Dense, Sparse).
*   $r_m(d)$: The rank of document $d$ retrieved by method $m$.
*   $k$: A smoothing constant (commonly set to 60).

## Two-Stage Retrieval (Dense + Sparse + Reranker) Python Template

```python
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct, VectorParams, Distance
from sentence_transformers import CrossEncoder

client = QdrantClient(":memory:")
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

def hybrid_search(query: str, top_k: int = 100):
    # Assume get_dense_vector and get_bm25_sparse_vector are defined
    dense_vec = get_dense_vector(query)
    sparse_vec = get_bm25_sparse_vector(query)
    
    dense_results = client.search(
        collection_name="docs", query_vector=dense_vec, limit=top_k
    )
    sparse_results = client.search(
        collection_name="docs", query_vector=sparse_vec, limit=top_k
    )
    
    # RRF Implementation
    rrf_scores = {}
    for rank, hit in enumerate(dense_results):
        rrf_scores[hit.id] = rrf_scores.get(hit.id, 0) + 1 / (60 + rank + 1)
    for rank, hit in enumerate(sparse_results):
        rrf_scores[hit.id] = rrf_scores.get(hit.id, 0) + 1 / (60 + rank + 1)
        
    sorted_candidates = sorted(rrf_scores.keys(), key=lambda x: rrf_scores[x], reverse=True)[:50]
    return sorted_candidates

def two_stage_retrieval(query: str):
    candidates = hybrid_search(query)
    documents = [get_doc_by_id(cid) for cid in candidates]
    
    # Reranking with Cross-Encoder
    pairs = [[query, doc] for doc in documents]
    scores = reranker.predict(pairs)
    
    reranked = [doc for _, doc in sorted(zip(scores, documents), reverse=True)]
    return reranked[:5]
```

## Self-RAG & CRAG Architecture Flowchart

```text
User Query
    |
    v
[Retriever] <------------------------------------+
    |                                            |
    v                                            |
[Retrieval Evaluator (Reflection Tokens)]        |
    |                                            |
    +--> Is Ambiguous / Low Confidence?          |
    |       |--> [Web Search Fallback (CRAG)] ---+
    |
    +--> Is Relevant?
            |--> [LLM Generator]
                    |
                    v
            [Faithfulness Evaluator]
                    |
                    +--> Supported? --> [Final Response]
                    |
                    +--> Hallucinated? -> [Reject / Rewrite]
```
