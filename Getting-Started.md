# 🚀 Getting Started

This guide walks you through setting up Semantic Desktop Search from scratch on macOS, Windows, or Linux.

---

## 🛠️ Prerequisites

Before you begin, make sure you have the following installed:

### Required

| Dependency | Version | Notes |
|------------|---------|-------|
| Node.js | 18+ | [nodejs.org](https://nodejs.org) |
| Python | 3.11 or 3.12 | ⚠️ Do NOT use 3.13 or 3.14 — `torch` has no wheels for these yet |
| Rust | Latest stable | [rustup.rs](https://rustup.rs) |
| Tauri v2 prerequisites | — | See [Tauri docs](https://tauri.app/start/prerequisites/) for your OS |

### macOS — Install Python 3.11 via Homebrew

If you're on macOS and have Python 3.13+ as your default:

```bash
brew install python@3.11
```

Verify:

```bash
python3.11 --version
# Python 3.11.x
```

---

## 📥 Installation

### 1 — Clone the repository

```bash
git clone https://github.com/MiGzY/semantic-desktop-search.git
cd semantic-desktop-search
```

### 2 — Make the scripts executable

```bash
chmod +x start.sh stop-servers.sh
```

### 3 — Run the app

```bash
./start.sh
```

`start.sh` handles everything automatically:

1. Detects Python 3.11 or 3.12 (installs via Homebrew if missing on macOS)
2. Creates a `.venv` inside `app/` and installs Python dependencies
3. Starts the FastAPI backend on `http://127.0.0.1:8000`
4. Installs frontend npm dependencies if needed
5. Starts the React dev server on `http://localhost:3000`
6. Launches the Tauri desktop window
7. Cleans up all processes when you close the app

> ⏱️ The first run takes longer — Python dependencies (~500MB including torch) and Rust crates need to download and compile.

---

## 🔎 First Use

### Step 1 — Index a directory

Once the app is open, click **📁 Browse** to pick a folder using the native file picker, or type a path directly into the input field (e.g. `/Users/you/Documents`).

Click **Index** to start. You'll see a live counter showing how many chunks have been embedded. Depending on the size of the folder this can take a few minutes.

> 💾 The index is saved to `app/data/` and persists between restarts — you won't need to re-index every time.

### Step 2 — Search

Type a natural language query into the search bar and press **Enter** or click **Search**.

Examples:
- *"meeting notes about the Q3 budget"*
- *"Python script that processes CSV files"*
- *"letter to the landlord about repairs"*

Results show the file path, a matching text snippet, and a similarity score.

---

## 🛑 Stopping the App

To stop all running servers:

```bash
./stop-servers.sh
```

This kills both the backend (port 8000) and the frontend dev server (port 3000).

---

## 🔄 Resetting the Index

To wipe the index and start fresh:

```bash
curl -X DELETE http://127.0.0.1:8000/index
```

Or delete the `app/data/` folder manually.

---

## ⚙️ Manual Setup (without start.sh)

If you prefer to start each layer manually:

**Backend:**
```bash
cd app
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
```

**Frontend** (in a new terminal):
```bash
cd frontend
npm install
npm start
```

**Tauri** (in a new terminal, from the project root):
```bash
npx tauri dev
```

> ⚠️ Always start the backend and frontend **before** running Tauri, or the desktop window will have nothing to load.

---

## ✅ Verify Everything is Working

With the backend running, check the health endpoint:

```bash
curl http://127.0.0.1:8000/health
# {"status":"ok","indexed_files":0}
```

If you see that response, the backend is up and ready.

---

## 🔗 Next Steps

- [Architecture](Architecture) — understand how the three layers fit together
- [Backend API](Backend-API) — explore the API endpoints directly
- [Troubleshooting](Troubleshooting) — if something isn't working
