# Module 3: Advanced Retrieval-Augmented Generation (RAG)

Welcome to Module 3 of the Prompt Engineering & Advanced Reasoning curriculum. In this module, we will move beyond naive vector search and explore production-grade architecture patterns required to build highly accurate, hallucination-resistant, and context-aware RAG pipelines. 

RAG is fundamentally a data engineering problem disguised as an AI problem. An LLM is only as intelligent as the context it is provided. If your retrieval engine surfaces fragmented, irrelevant, or out-of-context data, the LLM will confidently generate incorrect answers. To solve this, we must optimize every phase of the pipeline: from how documents are chunked, to how queries are interpreted, to how retrieved candidates are reranked, and finally, how the LLM evaluates the results before showing them to the user.

---

## 1. Advanced Chunking Strategies

The most common point of failure in beginner RAG pipelines is naive fixed-size chunking. 

### The Limitations of Naive Fixed-Character Chunking
Naive chunkers split text arbitrarily based on character count (e.g., exactly every 500 characters). This strategy is blind to semantic boundaries.
*   **Splitting Sentences:** It frequently slices a sentence in half, destroying the grammatical structure.
*   **Orphaned Context:** If paragraph 1 introduces "Project Apollo" and paragraph 2 discusses its budget, a split between them results in paragraph 2 lacking the critical subject context.
*   **Destroying Semantic Units:** Code blocks, tables, and lists are shattered, rendering them incomprehensible to the LLM.

### Recursive Character Chunking
To mitigate the worst effects of fixed chunking, we use hierarchical splitters. A Recursive Character Text Splitter tries to split on the largest logical boundary first (like double newlines `\n\n`), and only falls back to smaller boundaries if the chunk is still too large.

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

text = """
Your massive enterprise document goes here. 
It might contain multiple sections, tables, and paragraphs.
"""

# Hierarchical splitting prioritizing paragraph breaks, then lines, then spaces
text_splitter = RecursiveCharacterTextSplitter(
    separators=["\n\n", "\n", " ", ""],
    chunk_size=1000,
    chunk_overlap=200,
    length_function=len,
    is_separator_regex=False
)

chunks = text_splitter.split_text(text)
for i, chunk in enumerate(chunks):
    print(f"Chunk {i+1} Length: {len(chunk)} characters")
```

### Semantic Chunking
Semantic chunking abandons character limits entirely. Instead, it computes the embedding for every single sentence in a document. It then calculates the cosine distance between consecutive sentences. If the semantic distance spikes past a certain threshold (e.g., the 95th percentile of all distances in the document), the system identifies a topic shift and creates a split.

```python
import numpy as np
from sklearn.metrics.pairwise import cosine_similarity
from sentence_transformers import SentenceTransformer

model = SentenceTransformer('all-MiniLM-L6-v2')

def semantic_chunking(text: str, percentile_threshold: float = 95.0):
    # 1. Split into raw sentences using simple heuristics (in production, use NLTK/Spacy)
    sentences = text.replace('!', '.').replace('?', '.').split('.')
    sentences = [s.strip() for s in sentences if len(s.strip()) > 10]
    
    if not sentences:
        return []
        
    # 2. Embed all sentences
    embeddings = model.encode(sentences)
    
    # 3. Calculate consecutive distances
    distances = []
    for i in range(len(embeddings) - 1):
        sim = cosine_similarity([embeddings[i]], [embeddings[i+1]])[0][0]
        distances.append(1 - sim) # Cosine distance
        
    # 4. Find split points based on threshold
    threshold = np.percentile(distances, percentile_threshold)
    
    chunks = []
    current_chunk = [sentences[0]]
    
    for i, dist in enumerate(distances):
        if dist > threshold:
            # Topic shift detected, close the current chunk
            chunks.append(". ".join(current_chunk) + ".")
            current_chunk = [sentences[i+1]]
        else:
            current_chunk.append(sentences[i+1])
            
    if current_chunk:
        chunks.append(". ".join(current_chunk) + ".")
        
    return chunks
    
# Example usage:
# doc = "Machine learning is fascinating. It uses data to train models. However, baking a cake requires flour. Sugar is also important."
# chunks = semantic_chunking(doc)
# Expected chunks: ["Machine learning is fascinating. It uses data to train models.", "However, baking a cake requires flour. Sugar is also important."]
```

### Parent-Document / Hierarchical Chunking
There is a fundamental tension in RAG:
*   **Retrieval** prefers small chunks (100 tokens) for high-precision, low-noise vector matching.
*   **Generation** prefers large chunks (1000 tokens) so the LLM has broad context.

Parent-Document chunking solves this by creating two layers. We split the document into large Parent chunks, and then subdivide them into small Child chunks. We embed the Child chunks for search. When a search hits a Child chunk, we look up its Parent ID and pass the entire Parent chunk to the LLM.

```python
from uuid import uuid4
from qdrant_client import QdrantClient
from qdrant_client.models import PointStruct, VectorParams, Distance

def create_parent_child_index(text: str):
    parents = RecursiveCharacterTextSplitter(chunk_size=2000).split_text(text)
    child_splitter = RecursiveCharacterTextSplitter(chunk_size=200)
    
    vector_store = [] # For child embeddings (to be sent to Qdrant)
    doc_store = {}    # Key-value store for parent raw text (MongoDB, Redis, or dict)
    
    for parent_text in parents:
        parent_id = str(uuid4())
        doc_store[parent_id] = parent_text
        
        children = child_splitter.split_text(parent_text)
        for child_text in children:
            vector_store.append({
                "id": str(uuid4()),
                "text": child_text,
                "parent_id": parent_id
            })
            
    return vector_store, doc_store

def parent_document_retrieval(query: str, client: QdrantClient, model, doc_store: dict):
    query_vector = model.encode(query).tolist()
    
    # 1. Search against child chunks
    search_results = client.search(
        collection_name="child_chunks",
        query_vector=query_vector,
        limit=5
    )
    
    # 2. Extract parent IDs and deduplicate
    parent_ids = list(set([hit.payload['parent_id'] for hit in search_results]))
    
    # 3. Retrieve full parent text
    final_context = [doc_store[pid] for pid in parent_ids]
    return final_context
```

### Document-Specific (AST) Chunking
For highly structured data like source code, character splitting is disastrous because it breaks loops and function definitions. Abstract Syntax Tree (AST) chunking parses the code grammatically and chunks by function, class, and method definitions. This requires language-specific parsers like `tree-sitter`.

---

## 2. Query Transformation & Expansion

User queries are notoriously terrible. They are short, ambiguous, and lack the specific vocabulary used in the source documents. Query transformation uses a fast LLM to intercept the query and rewrite it before it hits the vector database.

### Hypothetical Document Embeddings (HyDE)
Proposed by Gao et al. (2022), HyDE acknowledges that short questions embed poorly compared to long answers. HyDE asks an LLM to hallucinate a detailed answer to the user's question. Even if the facts are wrong, the *structure* and *vocabulary* of the hallucinated answer closely match the target document. We then embed this hallucinated document to perform the vector search.

```python
import openai
from qdrant_client import QdrantClient

def generate_hyde_document(query: str) -> str:
    prompt = f"""
    Please write a detailed, professional document that answers this question: 
    {query}
    
    Write it as if it were a snippet from an official corporate manual. 
    Do not worry if the facts are strictly accurate; just ensure the tone, structure, 
    and vocabulary are what you would expect to find in the target document.
    """
    
    response = openai.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.7
    )
    return response.choices[0].message.content

def hyde_search(query: str, client: QdrantClient, model):
    hypothetical_doc = generate_hyde_document(query)
    print(f"Generated HyDE Doc:\n{hypothetical_doc}\n")
    
    # Embed the hallucinated document instead of the user's short query!
    query_vector = model.encode(hypothetical_doc).tolist()
    
    results = client.search(
        collection_name="enterprise_docs",
        query_vector=query_vector,
        limit=5
    )
    return results
```

### Multi-Query Expansion
To overcome vocabulary mismatch, we generate 3 to 5 synonymous variations of the user's query and run parallel searches for all of them.

```python
def multi_query_expansion(query: str):
    prompt = f"""
    You are an AI language model assistant. Your task is to generate 3 
    different versions of the given user question to retrieve relevant documents from a vector database. 
    By generating multiple perspectives on the user question, your goal is to help
    the user overcome some of the limitations of the distance-based similarity search.
    
    Provide these alternative questions separated by newlines.
    Original question: {query}
    """
    
    response = openai.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    
    variations = response.choices[0].message.content.strip().split('\n')
    variations = [v.strip() for v in variations if v.strip()]
    
    # Run search for the original + all variations
    all_queries = [query] + variations
    return all_queries
```

### Step-Back Question Generation
Sometimes queries are too specific. Step-Back Prompting asks the LLM to generate a broader, more foundational question. For example, if the query is "Why did my API call to /v1/users return 403?", the step-back query might be "What are the authentication and RBAC requirements for the /v1/ API?". Retrieving on both provides both specific debugging info and broad systemic context.

---

## 3. Contextual Retrieval & Late Chunking

### Anthropic Contextual Retrieval
When a document is chunked, the chunks lose their global context. A chunk might say "Revenue fell by 10%," omitting that the document is the "2020 Q2 Financial Report for Acme Corp." 
Contextual Retrieval prepends a unique explanation to every single chunk.

```python
def generate_context_for_chunk(doc_text: str, chunk_text: str):
    prompt = f"""
    <document>
    {doc_text}
    </document>
    
    <chunk>
    {chunk_text}
    </chunk>
    
    Please give a short, succinct context to situate this chunk within the overall document 
    for the purposes of improving search retrieval of the chunk. Answer only with the succinct context and nothing else.
    """
    
    response = openai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content.strip()

def process_document_with_context(doc_text: str):
    chunks = RecursiveCharacterTextSplitter(chunk_size=500).split_text(doc_text)
    
    contextualized_chunks = []
    for chunk in chunks:
        context = generate_context_for_chunk(doc_text, chunk)
        # Prepend the context to the chunk
        enriched_chunk = f"{context}\n\n{chunk}"
        contextualized_chunks.append(enriched_chunk)
        
    return contextualized_chunks
```
This simple trick reduces retrieval failures by up to 49%, according to Anthropic's research.

### Late Chunking (Jina AI / ColBERT)
Standard early chunking forces the transformer to process chunks independently. Late Chunking passes the *entire* document (e.g., 8000 tokens) through the embedding encoder in one pass. The attention mechanism contextualizes every token against the entire document. Only after this global pass are the token embeddings pooled into chunk-level vectors. This preserves long-range semantic dependencies that early chunking destroys.

---

## 4. Hybrid Search & Cross-Encoder Reranking

### Dense vs Sparse Retrieval
*   **Dense Retrieval (Embeddings):** Excels at conceptual matching and synonyms. Fails miserably at exact keyword matching (SKUs, acronyms, specific names).
*   **Sparse Retrieval (BM25):** Excels at exact keyword matching using TF-IDF token overlap. Fails completely at conceptual variations.

To get the best of both worlds, we run both in parallel. This is called Hybrid Search.

### Reciprocal Rank Fusion (RRF)
We cannot simply add Dense and Sparse scores together because they operate on completely different scales. Dense scores are typically 0.0 to 1.0. BM25 scores can be 10.0 to 500.0. 
RRF merges the lists based purely on their ranking positions.

Formula: $RRF(d) = \sum_{m \in M} \frac{1}{k + r_m(d)}$

```python
def reciprocal_rank_fusion(dense_results: list[str], sparse_results: list[str], k: int = 60):
    rrf_scores = {}
    
    for rank, doc_id in enumerate(dense_results):
        rrf_scores[doc_id] = rrf_scores.get(doc_id, 0.0) + (1.0 / (k + rank + 1))
        
    for rank, doc_id in enumerate(sparse_results):
        rrf_scores[doc_id] = rrf_scores.get(doc_id, 0.0) + (1.0 / (k + rank + 1))
        
    # Sort documents by their new RRF score
    sorted_docs = sorted(rrf_scores.items(), key=lambda item: item[1], reverse=True)
    return [doc_id for doc_id, score in sorted_docs]
```

### Two-Stage Retrieval with Cross-Encoders
Bi-Encoders (standard embeddings) are fast but shallow. Cross-Encoders are slow but incredibly accurate because they perform word-by-word cross-attention between the query and the document. 

1.  **Stage 1 (Retrieval):** Use Hybrid Search to pull the top 100 candidate documents instantly.
2.  **Stage 2 (Reranking):** Pass those 100 documents and the query through a Cross-Encoder to re-score and select the top 5.

```python
from sentence_transformers import CrossEncoder

# Load a reranker model (BGE-Reranker or MS-MARCO)
reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

def rerank_candidates(query: str, documents: list[str], top_k: int = 5):
    # Prepare query-document pairs
    pairs = [[query, doc] for doc in documents]
    
    # Predict relevance scores
    scores = reranker.predict(pairs)
    
    # Sort documents by score
    scored_docs = zip(scores, documents)
    sorted_docs = sorted(scored_docs, key=lambda x: x[0], reverse=True)
    
    return [doc for score, doc in sorted_docs[:top_k]]
```

---

## 5. Self-RAG & Corrective RAG (CRAG)

Modern RAG architectures treat the LLM as an active agent, not a passive text generator. 

### Self-RAG (Asai et al., 2023)
Self-RAG trains an LLM to actively reflect on its own behavior using specialized tokens:
*   `[Retrieve]`: Decides if querying the vector DB is even necessary.
*   `[IsRel]`: Evaluates if the returned chunk is actually relevant to the question.
*   `[IsSup]`: Checks if the sentence it is currently generating is fully supported by the chunk.
*   `[IsUse]`: Evaluates if the overall response is highly useful to the user.

By gating generation behind these reflection tokens, the model can reject bad context and rewrite hallucinated claims on the fly.

### Corrective RAG (CRAG) (Yan et al., 2024)
CRAG inserts a dedicated Retrieval Evaluator immediately after vector search. The evaluator scores the retrieved documents.
*   If **Correct**: Proceed to generation (with document refinement to drop noisy sentences).
*   If **Incorrect**: The vector DB failed. Discard the results, generate a web search query, and fallback to live internet search using Tavily or Bing.
*   If **Ambiguous**: Combine the vector DB results with a supplemental web search.

```python
import json

# Simplified CRAG Implementation
def crag_workflow(query: str, internal_docs: list):
    
    # 1. Evaluate Retrieval
    confidence = evaluate_retrieval(query, internal_docs)
    print(f"Retrieval Evaluator Confidence: {confidence}")
    
    if confidence == "Incorrect":
        print("Local search failed. Falling back to web search...")
        web_results = tavily_search(query)
        final_context = web_results
        
    elif confidence == "Ambiguous":
        print("Local search ambiguous. Supplementing with web search...")
        web_results = tavily_search(query)
        final_context = internal_docs + web_results
        
    else:
        print("Local search successful. Applying document refinement...")
        final_context = refine_documents(query, internal_docs)
        
    # Final Generation
    return generate_answer(query, final_context)

def evaluate_retrieval(query: str, docs: list) -> str:
    # Use a small fast LLM to grade the relevance
    prompt = f"""
    Given the following query and a set of retrieved documents, determine if the documents contain 
    sufficient and accurate information to answer the query.
    
    Query: {query}
    Documents: {json.dumps(docs)}
    
    Reply strictly with one of the following words: CORRECT, INCORRECT, or AMBIGUOUS.
    """
    
    response = openai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        temperature=0.0
    )
    return response.choices[0].message.content.strip().upper()

def refine_documents(query: str, docs: list) -> list:
    """Uses an LLM to extract only the sentences relevant to the query."""
    prompt = f"Extract only the bullet points relevant to answering '{query}' from this text: {docs}"
    response = openai.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    return [response.choices[0].message.content]

def tavily_search(query: str) -> list:
    """Mock implementation of a web search tool like Tavily."""
    return ["Web Search Result: The latest API update requires OAuth 2.0."]
    
def generate_answer(query: str, context: list) -> str:
    prompt = f"Answer the query: '{query}' based strictly on the following context:\n{context}"
    response = openai.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content
```

### 6. GraphRAG: Combining Knowledge Graphs with Vector Search

While vector databases are excellent at finding semantically similar chunks, they struggle significantly with multi-hop reasoning. Multi-hop reasoning requires connecting discrete pieces of information scattered across different documents to form a coherent answer.

For example, consider the question: *"Who is the CEO of the company that acquired the startup founded by Jane Doe?"*
A vector database would embed this query and likely retrieve documents about Jane Doe or CEOs, but it would almost certainly fail to retrieve the specific sequence of documents required to answer the question, because the intermediate documents (e.g., the document stating "Acme Corp acquired DataStartup") don't share semantic overlap with the final query.

#### The GraphRAG Solution
GraphRAG (Graph Retrieval-Augmented Generation) solves this by constructing a Knowledge Graph (KG) over the corpus prior to indexing. 
1.  **Entity Extraction:** An LLM scans the corpus and extracts entities (people, organizations, concepts) and their relationships (CEO_OF, ACQUIRED_BY, FOUNDED_BY).
2.  **Graph Construction:** These entities are loaded into a graph database (like Neo4j).
3.  **Graph + Vector Hybrid:** Each node in the graph (e.g., "Acme Corp") also contains a vector embedding of its textual description.

When a query is received:
1.  The system identifies the core entities in the query ("Jane Doe").
2.  It traverses the graph along the edges (Jane Doe -> FOUNDED -> DataStartup -> ACQUIRED_BY -> Acme Corp -> HAS_CEO -> John Smith).
3.  The text from all these connected nodes is retrieved, concatenated, and passed to the LLM.

```python
# Conceptual GraphRAG Traversal
def graph_rag_search(query: str, neo4j_driver, llm_router):
    # 1. Extract entities from query
    entities = llm_router.extract_entities(query) # e.g., ["Jane Doe"]
    
    # 2. Cypher Query for multi-hop traversal
    cypher_query = """
    MATCH (p:Person {name: $name})-[:FOUNDED]->(s:Company)-[:ACQUIRED_BY]->(c:Company)-[:HAS_CEO]->(ceo:Person)
    RETURN p.name, s.name, c.name, ceo.name, c.description
    """
    
    with neo4j_driver.session() as session:
        result = session.run(cypher_query, name=entities[0])
        records = result.data()
        
    # 3. Format context for LLM
    context = ""
    for r in records:
        context += f"{r['p.name']} founded {r['s.name']}, which was acquired by {r['c.name']}. The CEO is {r['ceo.name']}. "
        
    return generate_answer(query, context)
```

### 7. Advanced RAG Evaluation Metrics (RAGAS framework)

You cannot improve what you cannot measure. The industry standard for evaluating RAG pipelines is the RAGAS (Retrieval Augmented Generation Assessment) framework, which relies on "LLM-as-a-Judge" to score pipelines without requiring human-annotated datasets.

#### 1. Faithfulness (Hallucination Rate)
Measures whether the generated answer is strictly grounded in the retrieved context.
*   **Formula:** $Faithfulness = \frac{\text{Number of supported claims}}{\text{Total number of generated claims}}$
*   **Evaluation Method:** An LLM extracts all claims from the generated answer. It then checks the retrieved context to see if each claim can be inferred from the context.

#### 2. Answer Relevance
Measures how directly the generated answer addresses the user's initial query.
*   **Evaluation Method:** An LLM is given the generated answer and asked to reverse-engineer the original question. The embedding of the reverse-engineered question is compared to the embedding of the actual user question via cosine similarity. High similarity implies high relevance.

#### 3. Context Precision (Retrieval Quality)
Measures whether the most relevant documents were ranked at the top of the retrieved list.
*   **Formula:** Uses Mean Average Precision (MAP) at K. If a relevant document is at rank 1, it contributes heavily to the score. If it's at rank 10, its contribution is heavily discounted.

#### 4. Context Recall
Measures whether the retrieved context contains all the necessary information to answer the question perfectly.
*   **Evaluation Method:** An LLM is given the ground-truth answer and the retrieved context. It determines if the ground-truth answer can be fully reconstructed using *only* the retrieved context.

```python
from ragas import evaluate
from ragas.metrics import faithfulness, answer_relevancy, context_precision, context_recall
from datasets import Dataset

# Construct an evaluation dataset
eval_data = {
    "question": ["How do I reset my password?", "What is the Q3 revenue?"],
    "answer": ["Go to settings and click reset.", "The Q3 revenue was $40M."],
    "contexts": [
        ["Navigate to the user dashboard. Click settings. Select reset password."],
        ["Financial report: Q3 revenue jumped to $40M."]
    ],
    "ground_truths": [
        ["Users can reset passwords via the settings menu."],
        ["Q3 revenue was 40 million dollars."]
    ]
}

dataset = Dataset.from_dict(eval_data)

# Run the RAGAS evaluation
results = evaluate(
    dataset,
    metrics=[
        faithfulness,
        answer_relevancy,
        context_precision,
        context_recall
    ]
)

print(results)
# Output: {'faithfulness': 0.95, 'answer_relevancy': 0.88, 'context_precision': 1.0, 'context_recall': 0.90}
```

### 8. Handling Security, RBAC, and Tenant Isolation

In an enterprise environment, semantic relevance is subordinate to security. A semantic search for "executive salary" must NEVER return the CEO's salary to a junior analyst, even if the cosine similarity is 0.99.

This is handled via metadata filtering at the database layer.

1.  **Ingestion Phase:** Every chunk is annotated with strict Access Control Lists (ACLs).
    ```json
    {
      "text": "CEO salary is $500k.",
      "metadata": {
        "tenant_id": "company_A",
        "allowed_roles": ["admin", "executive"]
      }
    }
    ```

2.  **Retrieval Phase:** The query is wrapped in a strict Boolean filter. The vector database evaluates the Boolean filter *first* (using inverted indexes), restricting the search space to only authorized chunks. Only then does the vector similarity search execute.

```python
def secure_search(query: str, user_role: str, tenant_id: str, client: QdrantClient):
    query_vector = model.encode(query).tolist()
    
    # Define strict pre-filtering conditions
    filter_condition = models.Filter(
        must=[
            models.FieldCondition(
                key="tenant_id",
                match=models.MatchValue(value=tenant_id)
            ),
            models.FieldCondition(
                key="allowed_roles",
                match=models.MatchAny(any=[user_role, "public"])
            )
        ]
    )
    
    # Execute search with filter
    results = client.search(
        collection_name="enterprise_docs",
        query_vector=query_vector,
        query_filter=filter_condition,
        limit=5
    )
    return results
```

### Conclusion
By implementing semantic chunking, HyDE, contextual retrieval, hybrid cross-encoder pipelines, CRAG, and GraphRAG, you transition from a brittle, hallucination-prone vector matching script to an enterprise-grade AI system capable of dynamic reasoning, self-correction, and secure data access.
