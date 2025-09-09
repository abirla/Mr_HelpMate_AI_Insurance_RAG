# HelpMateAI: AI-Powered Insurance Search

RAG system for answering insurance policy questions with accurate citations.

## Features
- PDF document processing with table extraction
- Semantic search with intelligent caching
- Cross-encoder re-ranking for better results
- GPT-3.5 responses with proper source citations

## Installation
```bash
pip install -U -q pdfplumber tiktoken openai chromadb sentence-transformers pandas numpy
```

## Setup
1. Set OpenAI API key in Colab secrets as `OPENAI_API_KEY`
2. Upload PDF document to session
3. Update `document_path` in code

## Usage
```python
# Complete pipeline
answer_my_question()

# Or step by step
doc_df = generate_doc_df("your-policy.pdf")
# Run embedding cells
query = "What are eligibility criteria?"
results_df = semantic_search_with_cache(query, cache_collection, insurance_collection)
response = generate_response(query, results_df)
```

## Architecture
- **Embedding Layer**: 300-word sentence-boundary chunks with OpenAI embeddings
- **Search Layer**: ChromaDB with cache + cross-encoder re-ranking  
- **Generative Layer**: GPT-3.5-turbo with citation requirements

## Key Functions
| Function | Purpose |
|----------|---------|
| `extract_text_from_pdf()` | Process PDF with layout preservation |
| `chunk_text_by_sentence()` | Create 300-word chunks with overlap |
| `semantic_search_with_cache()` | Cached semantic search |
| `generate_response()` | LLM response with citations |

## Configuration
```python
chunk_size = 300           # Words per chunk
cache_threshold = 0.2      # Cache hit threshold
n_results = 10            # Initial search results
```

## Models Used
- Embeddings: `text-embedding-ada-002`
- Re-ranking: `cross-encoder/ms-marco-MiniLM-L-6-v2`
- Generation: `gpt-3.5-turbo`

## Example Queries
- "What are the eligibility criteria?"
- "How do I file a claim?"
- "What is the premium payment schedule?"

## Limitations
- Single PDF processing only
- Requires OpenAI API access
- Session-based cache (non-persistent)