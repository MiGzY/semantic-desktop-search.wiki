# 🔧 Troubleshooting

This page covers every error and issue encountered during development, along with their fixes.

---

## Backend Issues

### `zsh: no such file or directory: .venv/bin/activate`

The virtual environment hasn't been created yet, or was created with the wrong Python version.

**Fix:**
```bash
cd app
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

### `source: no such file or directory: .venv/bin/activate`

The `.venv` folder exists but `activate` is missing, meaning the venv creation failed silently.

**Fix — use the full absolute path:**
```bash
source $(pwd)/.venv/bin/activate
```

Or verify the venv was created correctly:
```bash
ls .venv/bin/
# Should show: activate, pip, python3, uvicorn etc.
```

If the file isn't there, delete and recreate:
```bash
rm -rf .venv
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

### `ERROR: Cannot install requirements.txt — conflicting dependencies (torch)`

`torch` has no wheels for Python 3.13 or 3.14. You must use Python 3.11 or 3.12.

**Fix:**
```bash
brew install python@3.11
rm -rf .venv
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

To verify which Python your venv is using:
```bash
.venv/bin/python --version
# Should show: Python 3.11.x
```

---

### `ModuleNotFoundError: No module named 'fastapi'`

Uvicorn is running from the system Homebrew installation instead of the one inside your `.venv`.

**Fix — always use the full venv path:**
```bash
.venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
```

To confirm which uvicorn is being used:
```bash
which uvicorn
# Bad:  /usr/local/bin/uvicorn  (system)
# Good: .../app/.venv/bin/uvicorn  (venv)
```

---

### `NameError: name 'nn' is not defined` (transformers bug)

This is a bug in `transformers 4.57.x`. The fix is to pin transformers to a version below 4.57.

**Fix:**
```bash
.venv/bin/pip install "transformers>=4.41.0,<4.57.0"
```

This is already pinned in `requirements.txt` — if you see this error, reinstall dependencies:
```bash
.venv/bin/pip install -r requirements.txt
```

---

### `RuntimeError: Numpy is not available`

Torch was compiled against a different version of NumPy than what is installed. This happens when NumPy 2.x is present.

**Fix:**
```bash
.venv/bin/pip install "numpy<2.0.0"
.venv/bin/pip install --force-reinstall torch
```

NumPy is already pinned to `<2.0.0` in `requirements.txt`. If you see this error, your `.venv` may have been created before the pin was added — recreate it:
```bash
rm -rf .venv
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

### `[Errno 48] address already in use` (port 8000)

Another process is already running on port 8000.

**Fix:**
```bash
./stop-servers.sh
```

Or kill it manually:
```bash
kill -9 $(lsof -ti :8000)
```

If the port is still in use after `stop-servers.sh`, try with sudo:
```bash
sudo lsof -i :8000
```

---

### `POST /ingest HTTP/1.1" 500 — FileNotFoundError: Directory not found`

The path you entered doesn't exist on your machine.

**Fix:** Make sure you're using the full absolute path starting with `/Users/`:

```
❌ /Migz/Downloads/Documents
✅ /Users/migz/Downloads/Documents
```

You can find the correct path by opening Terminal and running:
```bash
cd ~/Documents && pwd
# /Users/migz/Documents
```

---

### `POST /ingest HTTP/1.1" 500` after processing all batches

The embedding completed but failed during the NumPy conversion step. This is the `RuntimeError: Numpy is not available` issue — see above.

---

### Backend starts but immediately shuts down

Check the terminal output for the specific error. Common causes:

- Port already in use — run `./stop-servers.sh` first
- Wrong working directory — make sure you're inside `app/` when running uvicorn
- Missing `main.py` — confirm you're in the right folder with `ls`

---

## Frontend Issues

### `❌ Ingest failed: NetworkError when attempting to fetch resource`

The frontend can't reach the backend. The backend is not running or is on the wrong port.

**Fix:**
1. Start the backend first: `cd app && .venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000`
2. Verify it's running: `curl http://127.0.0.1:8000/health`
3. You should see: `{"status":"ok","indexed_files":0}`

---

### Toast notifications not showing

**Search toast** — confirms the backend is returning results. If missing, check the browser console for errors.

**Ingest toast** — an "Indexing in progress…" info toast fires immediately on click. If you don't see it, the `ToastProvider` may not be wrapping the component correctly. Confirm `App.jsx` is wrapped in `<ToastProvider>`.

---

## Tauri Issues

### `Error "tauri.conf.json": "identifier" is a required property`

The config is using the Tauri v1 format. The project uses Tauri v2 which has a different schema.

**Fix** — ensure `tauri.conf.json` starts with:
```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "identifier": "com.migz.semantic-desktop-search",
  ...
}
```

---

### `error: no targets specified in the manifest` (Cargo)

`src-tauri/src/main.rs` is missing.

**Fix** — create the file:
```rust
#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]

fn main() {
    tauri::Builder::default()
        .plugin(tauri_plugin_dialog::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

---

### `error: OUT_DIR env var is not set` (Cargo)

`src-tauri/build.rs` is missing.

**Fix** — create the file:
```rust
fn main() {
    tauri_build::build()
}
```

And add `tauri-build` to `Cargo.toml`:
```toml
[build-dependencies]
tauri-build = { version = "2.0", features = [] }
```

---

### `failed to open icon .../icons/icon.png: No such file or directory`

The `src-tauri/icons/` folder is missing or incomplete.

**Fix** — generate icons using the Tauri CLI (recommended):
```bash
npx tauri icon path/to/your/icon.png
```

This generates all required sizes automatically including `icon.icns`, `icon.ico`, and all `Square*Logo.png` files for Windows.

---

### `PluginInitialization("dialog", "invalid type: map, expected unit")`

The `plugins.dialog` entry in `tauri.conf.json` is incorrectly formatted. The dialog plugin doesn't need any config — remove the `plugins` block entirely.

**Fix** — your `tauri.conf.json` should not include a `plugins` key.

---

### `dialog.open not allowed. Permissions: dialog:allow-open, dialog:default`

The dialog permission hasn't been granted in the capabilities file.

**Fix** — create `src-tauri/capabilities/default.json`:
```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "identifier": "default",
  "description": "Default capabilities",
  "windows": ["main"],
  "permissions": [
    "core:default",
    "dialog:allow-open"
  ]
}
```

---

### Browse button does nothing (in the browser)

The native folder picker (`window.__TAURI__.dialog`) only works inside the **Tauri desktop window**. It is not available in the browser at `localhost:3000`.

**Fix** — test the Browse button inside the Tauri window only. Type the path manually when using the browser.

---

### `asset not found: index.html`

Tauri can't find the frontend. The `devUrl` is missing from `tauri.conf.json`.

**Fix** — add the `build` section:
```json
"build": {
  "devUrl": "http://localhost:3000",
  "frontendDist": "../frontend/build"
}
```

Also make sure the React dev server is running **before** launching Tauri.

---

## General Tips

**Always start in the right order:**
```
1. Backend  (port 8000)
2. Frontend (port 3000)
3. Tauri
```

Use `./start.sh` to handle this automatically.

**Always use the venv uvicorn:**
```bash
# ✅ Correct
cd app && .venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000

# ❌ Wrong — uses system uvicorn, can't find fastapi
uvicorn main:app --host 127.0.0.1 --port 8000
```

**Check the health endpoint first:**
```bash
curl http://127.0.0.1:8000/health
```
If this returns `{"status":"ok"}` the backend is working. If it fails, the problem is with the backend, not the frontend or Tauri.

---

## 🔗 Related Pages

- [Getting Started](Getting-Started) — fresh installation guide
- [Architecture](Architecture) — how the three layers fit together
- [Backend API](Backend-API) — full API reference
- [Indexing](Indexing) — indexing errors and file type support
