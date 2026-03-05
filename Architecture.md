# 🏗️ Architecture

Semantic Desktop Search is built as three independent layers that communicate over HTTP. Each layer can be started, stopped, and developed independently.

---

## Overview

```
┌─────────────────────────────────────────────────────┐
│                  Tauri v2 (Rust)                     │
│              Native Desktop Wrapper                  │
│                                                      │
│  ┌───────────────────────────────────────────────┐  │
│  │           React 18 Frontend                   │  │
│  │         http://localhost:3000                 │  │
│  │                                               │  │
│  │   Search UI · Ingest Panel · Toast System     │  │
│  └──────────────────┬────────────────────────────┘  │
└─────────────────────│───────────────────────────────┘
                      │ HTTP (fetch)
                      ▼
        ┌─────────────────────────────┐
        │     FastAPI Backend         │
        │   http://127.0.0.1:8000     │
        │                             │
        │  /search  /ingest  /health  │
        └──────────┬──────────────────┘
                   │
        ┌──────────▼──────────────────┐
        │      Search Engine          │
        │                             │
        │  sentence-transformers      │
        │  all-MiniLM-L6-v2           │
        │                             │
        │  FAISS IndexFlatIP          │
        │  app/data/faiss.index       │
        │  app/data/metadata.pkl      │
        └─────────────────────────────┘
```

---

## Layer 1 — Tauri v2 Desktop Wrapper

Tauri wraps the React frontend in a native desktop window using the OS's built-in webview (WKWebView on macOS, WebView2 on Windows, WebKitGTK on Linux). This keeps the binary small — there's no bundled browser engine.

**Key files:**

| File | Purpose |
|------|---------|
| `src-tauri/src/main.rs` | App entry point, registers the dialog plugin |
| `src-tauri/tauri.conf.json` | Window config, dev URL, frontend dist path |
| `src-tauri/Cargo.toml` | Rust dependencies (tauri, tauri-plugin-dialog, serde) |
| `src-tauri/build.rs` | Required build script for `tauri::generate_context!()` |
| `src-tauri/capabilities/default.json` | Permissions — grants `dialog:allow-open` for the folder picker |
| `src-tauri/icons/` | App icons for all platforms and sizes |

**How the folder picker works:**

The **📁 Browse** button calls `window.__TAURI__.dialog.open()` which triggers a native OS folder picker. This only works inside the Tauri webview — not in the browser at `localhost:3000`. The `withGlobalTauri: true` config option injects `window.__TAURI__` into the webview automatically.

---

## Layer 2 — React 18 Frontend

A single-page React app served by `react-scripts` during development. It communicates with the FastAPI backend entirely over `fetch()` — there is no Tauri IPC involved for search or indexing.

**Key files:**

| File | Purpose |
|------|---------|
| `frontend/src/App.jsx` | Main UI — search bar, ingest panel, results list, progress bar |
| `frontend/src/api.js` | All `fetch()` calls to the backend (`/search`, `/ingest`, `/health`) |
| `frontend/src/ToastProvider.jsx` | Custom toast notification system (no external libraries) |

**Live indexing progress:**

While indexing, the frontend polls `/health` every second to get the current `indexed_files` count and displays it alongside a shimmer progress bar. Polling is managed with `setInterval` via a `useRef` so it cleans up correctly when indexing completes.

---

## Layer 3 — FastAPI Backend

A Python server that handles all file processing, embedding, and search. It runs on `http://127.0.0.1:8000` and is only accessible locally — it is never exposed to the network.

**Key files:**

| File | Purpose |
|------|---------|
| `app/main.py` | FastAPI app, CORS config, route definitions |
| `app/search.py` | FAISS index management, embedding, and search logic |
| `app/ingest.py` | Text extraction for all supported file types |
| `app/requirements.txt` | Pinned Python dependencies |
| `app/data/faiss.index` | Persisted FAISS vector index (auto-created) |
| `app/data/metadata.pkl` | Persisted chunk metadata — file paths and snippets (auto-created) |

---

## How Indexing Works

```
Directory path
      │
      ▼
Crawl all supported files (ingest.py)
      │
      ├── .txt .md .py .js etc  →  read as plain text
      ├── .pdf                  →  pdfplumber extracts text per page
      └── .docx                 →  python-docx extracts paragraphs
      │
      ▼
Split each file into overlapping word chunks
(chunk_size=300 words, overlap=50 words)
      │
      ▼
Encode chunks with sentence-transformers
(all-MiniLM-L6-v2, 384-dimensional embeddings)
      │
      ▼
Normalise embeddings (unit vectors for cosine similarity)
      │
      ▼
Add to FAISS IndexFlatIP (inner product = cosine on unit vectors)
      │
      ▼
Save index → app/data/faiss.index
Save metadata → app/data/metadata.pkl
```

---

## How Search Works

```
Natural language query
      │
      ▼
Encode query with same model (all-MiniLM-L6-v2)
      │
      ▼
Normalise query vector
      │
      ▼
FAISS IndexFlatIP.search(query_vector, top_k)
Returns top-k nearest chunk indices + similarity scores
      │
      ▼
Look up file path + snippet from metadata.pkl
      │
      ▼
Return [{path, snippet, score}] to frontend
```

---

## Data Flow Diagram

```
User types query
      │
      ▼
App.jsx → api.js → POST /search
                        │
                        ▼
                   search.py
                   encode query
                   FAISS search
                   lookup metadata
                        │
                        ▼
                   [{path, snippet, score}]
                        │
                        ▼
              App.jsx renders results
```

---

## Ports

| Service | Port | Notes |
|---------|------|-------|
| FastAPI backend | 8000 | Local only (`127.0.0.1`) |
| React dev server | 3000 | Development only |
| Tauri window | — | Loads from `devUrl` in dev, `frontendDist` in production |

---

## Startup Order

The three layers must start in this order:

```
1. FastAPI backend   (port 8000 must be ready)
2. React dev server  (port 3000 must be ready)
3. Tauri window      (loads from localhost:3000)
```

`start.sh` handles this automatically using `nc -z` to wait for each port before proceeding.

---

## 🔗 Related Pages

- [Getting Started](Getting-Started) — how to run the app
- [Backend API](Backend-API) — full API endpoint reference
- [Indexing](Indexing) — deep dive into chunking and embeddings
