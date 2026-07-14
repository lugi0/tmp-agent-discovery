# RAG Knowledge Base Agent

A retrieval-augmented generation agent that connects to your private document corpus and answers questions with cited sources. Built with LangGraph for flexible retrieval and reasoning chains.

## How It Works

1. User submits a question
2. The agent embeds the query and searches the vector database for relevant chunks
3. Optionally reranks results using a cross-encoder model
4. Feeds the top-K chunks into the LLM along with the question
5. Returns an answer with source citations

## Prerequisites

- A running vector database (Milvus, Qdrant, or PGVector)
- An embedding model endpoint (e.g., `nomic-embed-text` on vLLM)
- An LLM endpoint (e.g., `granite-3.1-8b-instruct` on vLLM)

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `EMBEDDING_MODEL_ENDPOINT` | Yes | URL of the embedding model serving endpoint |
| `VECTOR_DB_HOST` | Yes | Hostname and port of the vector database |
| `LLM_ENDPOINT` | Yes | URL of the LLM serving endpoint |
| `RERANKER_ENDPOINT` | No | URL of the reranker model (improves accuracy) |
| `CHUNK_SIZE` | No | Document chunk size in tokens (default: 512) |
| `TOP_K` | No | Number of chunks to retrieve (default: 5) |

## Quick Start

```bash
cd convention-agent
make init
make env
make run-app
```
