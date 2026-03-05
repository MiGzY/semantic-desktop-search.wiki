# 🐍 Backend API

The FastAPI backend runs locally on `http://127.0.0.1:8000` and is only accessible from the same machine — it is never exposed to the network.

Interactive API docs (Swagger UI) are available at `http://127.0.0.1:8000/docs` whenever the backend is running.

---

## Base URL

```
http://127.0.0.1:8000
```

---

## Endpoints

### `GET /health`

Returns the server status and the number of chunks currently in the index.

**Request**
```bash
curl http://127.0.0.1:8000/health
```

**Response**
```json
{
  "status": "ok",
  "indexed_files": 1684
}
```

| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Always `"ok"` if the server is running |
| `indexed_files` | integer | Total number of text chunks in the FAISS index |

---

### `POST /search`

Runs a semantic search against the FAISS index and returns the top matching chunks.

**Request body**

```json
{
  "query": "meeting notes about the Q3 budget",
  "top_k": 10
}
```

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `query` | string | ✅ | — | Natural language search query |
| `top_k` | integer | ❌ | `10` | Maximum number of results to return |

**Example**
```bash
curl -X POST http://127.0.0.1:8000/search \
  -H "Content-Type: application/json" \
  -d '{"query": "invoice from March", "top_k": 5}'
```

**Response**
```json
[
  {
    "path": "/Users/migz/Documents/finance/march-invoice.pdf",
    "snippet": "Invoice #1042 dated March 15 2026. Total amount due: £1,200.00. Payment terms: 30 days.",
    "score": 0.91
  },
  {
    "path": "/Users/migz/Documents/notes/q1-review.md",
    "snippet": "Reviewed all March invoices. Three outstanding payments flagged for follow-up.",
    "score": 0.78
  }
]
```

| Field | Type | Description |
|-------|------|-------------|
| `path` | string | Absolute path to the source file |
| `snippet` | string | The matching text chunk (up to 200 characters) |
| `score` | float | Cosine similarity score between 0 and 1 — higher is more relevant |

**Error responses**

| Status | Reason |
|--------|--------|
| `400` | Query is empty or whitespace only |
| `500` | Internal server error (e.g. model not loaded) |

---

### `POST /ingest`

Crawls a local directory, extracts text from all supported files, embeds the chunks, and adds them to the FAISS index. The index is saved to disk after ingestion.

**Request body**

```json
{
  "directory": "/Users/migz/Documents"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `directory` | string | ✅ | Absolute path to the directory to index |

**Example**
```bash
curl -X POST http://127.0.0.1:8000/ingest \
  -H "Content-Type: application/json" \
  -d '{"directory": "/Users/migz/Documents"}'
```

**Response**
```json
{
  "message": "Indexed 1684 files",
  "total": 1684
}
```

| Field | Type | Description |
|-------|------|-------------|
| `message` | string | Human-readable summary of what was indexed |
| `total` | integer | Total chunks now in the index (including previous runs) |

**Notes**
- Ingestion is additive — calling `/ingest` multiple times adds to the existing index rather than replacing it
- Large directories can take several minutes on first run while the embedding model processes each chunk
- Unsupported file types and files that fail to parse are skipped silently
- Use `DELETE /index` first if you want a clean re-index

**Error responses**

| Status | Reason |
|--------|--------|
| `500` | Directory not found, or embedding model failed to load |

---

### `DELETE /index`

Clears the entire FAISS index and deletes the persisted index files from disk. The server remains running and ready to accept a new `/ingest` request.

**Example**
```bash
curl -X DELETE http://127.0.0.1:8000/index
```

**Response**
```json
{
  "message": "Index cleared"
}
```

---

## CORS

The backend allows requests from the following origins:

| Origin | Used by |
|--------|---------|
| `http://localhost:3000` | React dev server |
| `tauri://localhost` | Tauri desktop window |

---

## Models

### `SearchRequest`

```python
class SearchRequest(BaseModel):
    query: str        # Required
    top_k: int = 10   # Optional, defaults to 10
```

### `SearchResult`

```python
class SearchResult(BaseModel):
    path: str      # Absolute file path
    snippet: str   # Matching text chunk (up to 200 chars)
    score: float   # Cosine similarity (0–1)
```

### `IngestRequest`

```python
class IngestRequest(BaseModel):
    directory: str   # Absolute path to directory
```

---

## Supported File Types

The `/ingest` endpoint processes the following extensions:

| Extension | Extraction method |
|-----------|------------------|
| `.txt` `.md` `.py` `.js` `.ts` `.jsx` `.tsx` | Plain text (UTF-8) |
| `.json` `.yaml` `.yml` `.toml` `.csv` | Plain text (UTF-8) |
| `.html` `.css` `.rst` | Plain text (UTF-8) |
| `.pdf` | pdfplumber (page-by-page) |
| `.docx` | python-docx (paragraph extraction) |

---

## Running the Backend Manually

```bash
cd app
source .venv/bin/activate
.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
```

With auto-reload during development:

```bash
.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

---

## 🔗 Related Pages

- [Architecture](Architecture) — how the backend fits into the full stack
- [Indexing](Indexing) — deep dive into chunking and embeddings
- [Troubleshooting](Troubleshooting) — common backend errors and fixes
