# Install Paths

Choose the setup that matches what you want to use:

| Feature | Option 1: Adom Hydrogen *(Recommended for beginners)* | Option 2: Standalone |
|---|---|---|
| **Best for** | Live interactive `/3d` probe guide + guided AI debugging | Minimal setup, offline 2D workbench with zero extra software |
| **Software required** | [Adom Hydrogen](https://adom.inc) desktop app + Adom account | [Python 3.8+](https://www.python.org/downloads/) + any modern browser |
| **Extra packages / plugins** | `adom/adom-3d-viewer` *(the only Adom plugin the live 3D view uses)* | **None** (Python standard library only — no `pip`, Node.js, or Docker) |
| **OS permissions** | Local Linux VM/workspace (WSL2 or Lima) + optional desktop permissions | **None** (local HTTP server on `localhost:8842` only) |
| **2D Workbench (`/`)** | Included | Included |
| **3D Board Model** | Live interactive `/3d` browser probe guide **and** GLB file | Static `board-model/assets/shark_board_3d.glb` in Quick Look, 3D Viewer, or Blender |

> [!IMPORTANT]
> **Windows, macOS, and Linux all use port `8842` by default.** Leave the terminal running while using the workbench, and press **Ctrl+C** when done.

---

## Option 1 — Adom Hydrogen (Live 3D Probe Guide + 2D Workbench)

![Interactive 3D guide showing both probe locations and the meter settings for a selected test](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/3D.jpg)

### Permissions Note
Unlike the standalone Python server, Adom Hydrogen creates a local Linux workspace (WSL2 on Windows or Lima on macOS) and includes an optional desktop bridge (**Adom Bridge**). During setup, you may be prompted for:
- Local VM / container setup and sign-in to an Adom account.
- Optional OS privacy permissions (such as macOS *Screen Recording*, *Accessibility*, or *Automation*) if you enable desktop features.

If you prefer not to install a VM or grant those permissions, use **Option 2 (Standalone)** below.

### Setup Steps
1. Install **[Adom Hydrogen](https://adom.inc)**, sign in, and finish first-run workspace setup ([wiki.adom.inc](https://wiki.adom.inc)).
2. Verify that `adom/adom-3d-viewer` is installed in your workspace (this is the **only** Adom plugin required by `/3d`):
   ```bash
   adom-wiki pkg list | grep adom-3d-viewer
   ```
   The viewer bundle lives at `~/.local/share/adom-3d-viewer-babylon9`, which `board-model/server.py` auto-detects. If it is missing, install it with:
   ```bash
   adom-wiki pkg install adom/adom-3d-viewer
   ```
3. Clone the repository and start the server in the **Hydrogen workspace terminal**:
   ```bash
   git clone https://github.com/1ichthys/Shark-ur2360ee-Debug.git
   cd Shark-ur2360ee-Debug
   python3 board-model/server.py
   ```
   You should see:
   ```text
   Shark UR2360EE 2D Board Model serving on http://0.0.0.0:8842/
   ```
4. Open either page in a regular browser or a Hydrogen webview tab:
   - **Interactive 3D Probe Guide:** `http://localhost:8842/3d`
   - **2D Board Workbench & Probe Logger:** `http://localhost:8842/`

---

## Option 2 — Standalone (Windows, macOS, Linux)

Runs 100% locally with **Python 3.8+** and zero third-party packages.

### 1. Download the Repository
- **Without Git:** Click **Code → Download ZIP** on [GitHub](https://github.com/1ichthys/Shark-ur2360ee-Debug), extract the archive, and open a terminal inside the extracted folder (the one containing `board-model/`).
- **With Git:**
  ```bash
  git clone https://github.com/1ichthys/Shark-ur2360ee-Debug.git
  cd Shark-ur2360ee-Debug
  ```

### 2. Start the Local Server

**Windows (PowerShell or Command Prompt):**
```powershell
python board-model\server.py
```
*(If `python` opens the Microsoft Store or isn't found, try `py board-model\server.py` — see [Troubleshooting](Troubleshooting#python-not-found-or-wrong-version).)*

**macOS or Linux:**
```bash
python3 board-model/server.py
```

### 3. Open the Workbench
- **2D Board Workbench:** open `http://localhost:8842/` in any browser.
- **3D Model (offline viewer):** open `board-model/assets/shark_board_3d.glb` directly in:
  - **macOS:** Quick Look (press Spacebar in Finder) or Blender
  - **Windows:** 3D Viewer or Blender
  - **Any OS:** Blender or a browser glTF viewer (such as [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/))

### Optional: Custom Port
If port `8842` is already in use, set `PORT` before starting the server:
- **macOS / Linux:** `PORT=9000 python3 board-model/server.py`
- **Windows PowerShell:** `$env:PORT=9000; python board-model\server.py`
- **Windows CMD:** `set PORT=9000 && python board-model\server.py`

---

## Optional — Rebuilding `shark_board_3d.glb`

You do **not** need this to troubleshoot your vacuum — the pre-built 3D model is already included at `board-model/assets/shark_board_3d.glb`.

Only install these Python packages if you edit `board-model/board_data.json` and want to regenerate the `.glb` file (via `POST /api/build-3d` or CLI):

```bash
pip install numpy pillow mapbox-earcut
python3 board-model/build_3d_glb.py
```

---

## Using Any AI Assistant to Help Debug

You do not need Adom Hydrogen to debug with AI — the repository works with **Claude Code, Codex, Antigravity, Cursor, Windsurf, ChatGPT**, or any other coding assistant:

1. Open the cloned repository in your AI tool.
2. Tell it: **"Read `AGENT_GUIDE.md` and help me troubleshoot my Shark UR2360EE."**
3. Record your own multimeter measurements in `board-model/test_log.json` (which starts blank in a fresh clone) either through the browser UI or directly in chat.
4. Keep `docs/reference/case-study-test-log.json` and [How I Fixed Mine](How-I-Fixed-Mine) as a baseline to compare your readings against a verified solved fault.
