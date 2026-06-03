# Agentic RAG Chat Backend (FastAPI + LangChain + MongoDB Atlas)

This backend provides a `/chat` API endpoint that performs retrieval-augmented generation (RAG) over the provided CSV knowledge base.

## Tech

- FastAPI
- LangChain
- MongoDB Atlas Vector Search
- OpenAI models (`OPENAI_API_KEY` via env var)

## 1. Setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
```

Fill `.env` values:

- `OPENAI_API_KEY`
- `MONGODB_ATLAS_URI`
- `MONGODB_DB_NAME`
- `MONGODB_COLLECTION_NAME`
- `MONGODB_VECTOR_INDEX_NAME`

## 2. Create MongoDB Atlas Vector Index

In Atlas, create a **Vector Search Index** on your collection with this sample definition (adjust dimensions if you change embedding model):

```json
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}
```

Use index name matching `MONGODB_VECTOR_INDEX_NAME`.

## 3. Ingest CSV dataset

```bash
python -m scripts.ingest_kb --csv "C:\Users\731000242\Downloads\RAG-dataset\rag_sample_qas_from_kis.csv" --drop
```

## 4. Run locally

```bash
uvicorn app.main:app --reload --port 8000
```

Health check:

```bash
curl http://127.0.0.1:8000/health
```

## 5. Deploy to Railway

1. Push this repo to GitHub.
2. Create a new Railway project from the repo.
3. Add environment variables from `.env`.
4. Railway will run using `Procfile`:
   - `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
5. Verify deployed API:
   - `https://<railway-domain>/health`

## API

### POST `/chat`

Request:

```json
{
  "message": "How do I set up VPN access on my laptop?",
  "chat_history": [
    {"role": "user", "content": "Hi"},
    {"role": "assistant", "content": "Hello!"}
  ]
}
```

Response:

```json
{
  "answer": "...",
  "sources": [
    {
      "text": "...",
      "topic": "Configuring VPN Access for Remote Workers"
    }
  ]
}
```
