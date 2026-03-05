# 📂 Indexing

This page explains how Semantic Desktop Search processes your files — from crawling a directory to storing searchable vector embeddings.

---

## Overview

Indexing happens in four stages:

```
1. Crawl          — find all supported files in the directory
2. Extract        — pull text out of each file
3. Chunk          — split text into overlapping word windows
4. Embed & Store  — encode chunks as vectors, save to FAISS
```

---

## Stage 1 — Crawl

When you click **Index**, the backend receives the directory path and recursively walks it using Python's `rglob`, looking for every file with a supported extension.

```python
for ext in SUPPORTED_EXTENSIONS:
    for filepath in root.rglob(f"*{ext}"):
        ...
```

Files that fail to parse are skipped silently with a warning in the server log — they don't stop the rest of the indexing run.

---

## Stage 2 — Text Extraction

Each file is passed to `ingest.py`, which dispatches to the right extractor based on the file extension.

| File type | Extractor | Notes |
|-----------|-----------|-------|
| `.txt` `.md` `.py` `.js` `.ts` `.jsx` `.tsx` `.json` `.yaml` `.yml` `.toml` `.csv` `.html` `.css` `.rst` | Plain text reader | UTF-8 with `errors="ignore"` |
| `.pdf` | `pdfplumber` | Extracts text page by page |
| `.docx` | `python-docx` | Extracts paragraph by paragraph |

Files that return empty text after extraction are skipped entirely.

### Adding a new file type

To support a new file type, edit `ingest.py`:

1. Add the extension to `SUPPORTED_EXTENSIONS`:
```python
SUPPORTED_EXTENSIONS = [".txt", ".md", ..., ".epub"]  # add here
```

2. Add an extractor function:
```python
def _extract_epub(filepath: Path) -> str:
    # your extraction logic
    return text
```

3. Add a dispatch case in `extract_text()`:
```python
def extract_text(filepath: Path) -> str:
    ext = filepath.suffix.lower()
    if ext == ".pdf":
        return _extract_pdf(filepath)
    elif ext == ".epub":
        return _extract_epub(filepath)  # add here
    ...
```

---

## Stage 3 — Chunking

Rather than embedding entire files, the text is split into smaller overlapping **chunks**. This allows the search engine to pinpoint the exact section of a file that's relevant to a query.

**Current settings:**
```python
chunk_size = 300  # words per chunk
overlap    = 50   # words shared between adjacent chunks
```

**How it works:**

```
File text (word-level):
[w1 w2 w3 ... w300 | w301 ... w600 | ...]
                 ↑ overlap ↑
          [w251 ... w550]  [w501 ... w800]
```

The overlap ensures that sentences or ideas that fall near a chunk boundary aren't lost — they appear in both adjacent chunks.

**Example** — a 650-word document produces these chunks:

| Chunk | Words |
|-------|-------|
| 1 | 1 → 300 |
| 2 | 251 → 550 |
| 3 | 501 → 650 |

Each chunk also stores its first 200 characters as a **snippet**, which is what gets displayed in the search results.

---

## Stage 4 — Embedding & Storage

### The model

All chunks are encoded using **`all-MiniLM-L6-v2`** from the `sentence-transformers` library. This model:

- Produces **384-dimensional** dense vectors
- Is optimised for **semantic similarity** tasks
- Runs entirely **locally** — no API calls, no internet required
- Downloads automatically (~90MB) on first use and is cached in `~/.cache/huggingface/`

### Normalisation

Embeddings are **L2-normalised** to unit vectors before being stored:

```python
embeddings = model.encode(chunks, normalize_embeddings=True)
```

Normalising means the inner product between two vectors equals their cosine similarity. This lets FAISS's `IndexFlatIP` (inner product) index behave as a cosine similarity search.

### FAISS index

The normalised embeddings are added to a **`faiss.IndexFlatIP`** — a flat (brute-force) index that computes exact inner products against every stored vector at search time.

```python
dim = 384  # all-MiniLM-L6-v2 output dimension
index = faiss.IndexFlatIP(dim)
index.add(embeddings)  # shape: (n_chunks, 384)
```

`IndexFlatIP` is exact — it always returns the true top-k nearest neighbours. For most local document collections this is fast enough. For very large indexes (millions of chunks) an approximate index like `IndexIVFFlat` would be faster.

---

## Persistence

After each ingest run, the index and metadata are saved to disk:

| File | Format | Contents |
|------|--------|---------|
| `app/data/faiss.index` | Binary (FAISS format) | All 384-dim embeddings |
| `app/data/metadata.pkl` | Python pickle | List of `{path, snippet}` dicts |

The metadata list and FAISS index are kept in sync by position — `metadata[i]` always corresponds to the vector at index position `i`.

On startup, the backend loads both files automatically if they exist:

```python
def load_or_build_index(self):
    if INDEX_FILE.exists() and META_FILE.exists():
        self._index = faiss.read_index(str(INDEX_FILE))
        with open(META_FILE, "rb") as f:
            self._metadata = pickle.load(f)
```

---

## Additive Indexing

Indexing is **additive** — each call to `/ingest` appends new chunks to the existing index rather than replacing it. This means you can index multiple directories over time and search across all of them.

```
First run:   index Documents/   →  1,200 chunks
Second run:  index Downloads/   →  1,200 + 800 = 2,000 chunks
```

To start fresh, clear the index before re-indexing:

```bash
curl -X DELETE http://127.0.0.1:8000/index
```

---

## Performance

| Factor | Impact |
|--------|--------|
| Directory size | More files = longer first run |
| File type | PDFs are slower to extract than plain text |
| Hardware | Apple Silicon M-series runs torch significantly faster than Intel |
| First run | Model downloads ~90MB and warms up — subsequent runs are faster |
| Index persistence | Once indexed, restarts are instant — no re-embedding needed |

A typical Documents folder with ~500 files takes around 5–10 minutes on first index. The same index loads in under a second on subsequent starts.

---

## Lazy Model Loading

The embedding model is loaded **lazily** — it only initialises when the first `/ingest` or `/search` request arrives, not on server startup. This keeps startup time fast.

```python
_model = None

def _get_model():
    global _model
    if _model is None:
        from sentence_transformers import SentenceTransformer
        _model = SentenceTransformer("all-MiniLM-L6-v2")
    return _model
```

---

## 🔗 Related Pages

- [Architecture](Architecture) — how indexing fits into the full stack
- [Backend API](Backend-API) — the `/ingest` and `/search` endpoint reference
- [Troubleshooting](Troubleshooting) — common indexing errors and fixes
