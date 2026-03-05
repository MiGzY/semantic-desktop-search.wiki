# 🔍 Semantic Desktop Search — Wiki

Welcome to the Semantic Desktop Search wiki. This app lets you search your local files using **natural language** — powered by a React + Tauri frontend and a Python FastAPI backend with sentence-transformers embeddings and FAISS vector search.

---

## 📚 Pages

| Page | Description |
|------|-------------|
| [Home](Home) | You are here |
| [Getting Started](Getting-Started) | Installation, setup, and first run |
| [Architecture](Architecture) | How the app is structured |
| [Backend API](Backend-API) | FastAPI endpoints reference |
| [Indexing](Indexing) | How files are chunked and embedded |
| [Troubleshooting](Troubleshooting) | Common errors and fixes |
| [Release Guide](Release-Guide) | How to build and publish a release |

---

## 🏗️ What It Does

Semantic Desktop Search indexes files on your local machine and lets you find them using meaning rather than exact keywords. For example, searching *"notes about the project deadline"* will surface relevant documents even if they don't contain those exact words.

The app is split into three layers:

- **React 18 frontend** — search UI, ingest panel, live progress, toast notifications
- **FastAPI backend** — handles file ingestion, embedding, and vector search on `http://127.0.0.1:8000`
- **Tauri v2 wrapper** — packages everything as a native desktop app for macOS, Windows, and Linux

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Desktop wrapper | Tauri v2 (Rust) |
| Frontend | React 18, JavaScript |
| Backend | Python 3.11/3.12, FastAPI, uvicorn |
| Embeddings | sentence-transformers (`all-MiniLM-L6-v2`) |
| Vector index | FAISS (faiss-cpu) |
| File extraction | pdfplumber, python-docx |

---

## ⚡ Quick Start

```bash
git clone https://github.com/MiGzY/semantic-desktop-search.git
cd semantic-desktop-search
chmod +x start.sh stop-servers.sh
./start.sh
```

See the [Getting Started](Getting-Started) page for full setup instructions.

---

## 📂 Supported File Types

`.txt` `.md` `.py` `.js` `.ts` `.jsx` `.tsx` `.json` `.yaml` `.toml` `.csv` `.html` `.css` `.rst` `.pdf` `.docx`

---

## 🔗 Links

- [GitHub Repository](https://github.com/MiGzY/semantic-desktop-search)
- [Release Checklist](https://github.com/MiGzY/semantic-desktop-search/blob/main/RELEASE_CHECKLIST.md)
- [MIT License](https://github.com/MiGzY/semantic-desktop-search/blob/main/LICENSE)

---

*Built by Miguel Manzano · 2026*
