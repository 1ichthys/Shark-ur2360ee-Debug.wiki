# Troubleshooting

This page covers two areas:
1. **[Workbench & Software Issues](#workbench--software-issues)** — Python errors, port conflicts, localhost problems, and missing `/3d` viewer.
2. **[Board & Hardware Quick Triage](#board--hardware-quick-triage)** — Safety rules, common bench traps, and quick `T1`–`T8` reference.

---

## Workbench & Software Issues

### Page Won't Open (`localhost:8842` Connection Refused)
- **Make sure the terminal is still running.** Closing the terminal stops `server.py`. Restart it from the repository root:
  ```bash
  python3 board-model/server.py
  ```
- **Check the exact URL:** use `http://localhost:8842/` (not `https://`).
- **Verify the server is healthy:** open `http://localhost:8842/health` — it should return:
  ```json
  {"ok": true, "service": "shark-2d-board"}
  ```
- **Running from the wrong directory:** make sure your terminal is inside the folder that contains `board-model/` (if you unzipped `Shark-ur2360ee-Debug-main.zip`, `cd` into the inner `Shark-ur2360ee-Debug-main` folder first).

---

### Python Not Found or Wrong Version
The workbench requires **Python 3.8 or newer** (standard library only). Check your version:

- **macOS / Linux:**
  ```bash
  python3 --version
  ```
- **Windows (PowerShell / CMD):**
  ```powershell
  python --version
  ```
  If `python` is not recognized or opens the Microsoft Store on Windows:
  1. Try the Python Launcher: `py -3 board-model\server.py`
  2. Or install Python from [python.org/downloads](https://www.python.org/downloads/) and check **"Add python.exe to PATH"** during setup.

---

### Port `8842` Already in Use
If you see `OSError: [Errno 98] Address already in use` (Linux/macOS) or `[WinError 10048]` (Windows), another process — often an older `server.py` terminal — is already using port `8842`.

**Fastest fix — pick another port (e.g., `9000`):**
- **macOS / Linux:**
  ```bash
  PORT=9000 python3 board-model/server.py
  ```
- **Windows PowerShell:**
  ```powershell
  $env:PORT=9000; python board-model\server.py
  ```
- **Windows Command Prompt:**
  ```cmd
  set PORT=9000 && python board-model\server.py
  ```
Then open `http://localhost:9000/` (or `http://localhost:9000/3d`).

**Or stop the existing process on port `8842`:**
- **macOS / Linux:** `lsof -i :8842` → `kill <PID>`
- **Windows PowerShell:** `Get-NetTCPConnection -LocalPort 8842` → `Stop-Process -Id <OwningProcess>`

---

### Missing `/3d` View (`Optional 3D Viewer Bundle Not Installed`)
The live `/3d` page imports `adom-3d-viewer-babylon9.esm.js` from the first existing directory in this lookup order (see `board-model/server.py`):
1. The `VIEWER_3D_DIR` environment variable (if set)
2. `board-model/vendor/3d-viewer/`
3. `~/.local/share/adom-3d-viewer-babylon9` *(default Adom Hydrogen location)*

**How to fix:**
- **If using Adom Hydrogen:** verify the `adom/adom-3d-viewer` package is installed:
  ```bash
  ls ~/.local/share/adom-3d-viewer-babylon9/adom-3d-viewer-babylon9.esm.js
  ```
  If missing, install it and refresh the page:
  ```bash
  adom-wiki pkg install adom/adom-3d-viewer
  ```
- **If using Standalone (no Adom Hydrogen):** this message is expected on `/3d`. Use the full **[2D Board Workbench](http://localhost:8842/)** and open `board-model/assets/shark_board_3d.glb` in macOS Quick Look, Windows 3D Viewer, or Blender.
- **Custom viewer bundle location:** point `VIEWER_3D_DIR` at the folder containing `adom-3d-viewer-babylon9.esm.js`:
  ```bash
  VIEWER_3D_DIR=/path/to/adom-3d-viewer-babylon9 python3 board-model/server.py
  ```

---

### Rebuilding 3D Model Fails (`ModuleNotFoundError`)
Clicking Rebuild 3D (`POST /api/build-3d`) or running `python3 board-model/build_3d_glb.py` requires three optional Python packages (`numpy`, `Pillow`, `mapbox-earcut`). Install them only if you modify `board_data.json`:
```bash
pip install numpy pillow mapbox-earcut
```
You do **not** need these packages to run the 2D workbench or view the pre-built `shark_board_3d.glb`.

---

### Logged Readings Not Saving
- Bench readings are saved to `board-model/test_log.json` via `POST /api/log/test` and `POST /api/log/component`.
- Make sure `board-model/` is writable (avoid running directly inside a read-only ZIP preview — extract the ZIP first).
- To reset your log back to blank, replace `board-model/test_log.json` with:
  ```json
  {
    "tests": {},
    "components": {},
    "updated": null
  }
  ```

---

## Board & Hardware Quick Triage

> [!WARNING]
> **Mandatory Safety Rules — Read Before Probing**
> 1. **Unplug the battery** before EVERY **Continuity (`•)))`)**, **Resistance (`Ω`)**, and **Diode (`▶|`)** test.
> 2. **Use DC Volts (`V⎓`) ONLY** when the battery is connected (confirm `DC ⎓`, not `AC ~`).
> 3. **Never bypass cliff sensors** or tie phototransistor signals to `3.3 V` / `GND`.
> 4. **Never connect a `3.3 V` USB logic analyzer** to cliff/wall IR emitter pins (`12–16.3 V`).
> 5. **Never** unlock, erase, or reflash `U2001` (`GD32F303VET6`).

### Step 1 — Smartphone Camera IR Check
Power the robot on and view all **6 IR emitters** (Front Cliff, Side Cliff, and Wall IR on both Left and Right sides) through a smartphone camera:
- **All 3 emitters on one side are completely dark:** The 3 LEDs are wired in series. A single open via, broken trace, or dead LED anywhere in that chain shuts off all three. Run **`T1` → `T5` (battery unplugged)** to pinpoint the exact break.
- **Only 1 emitter is dark while the other 2 on the same side glow:** Not a series-chain open — check for a shorted LED, physical lens obstruction, or phototransistor (`Pin 2` / `Pin 6`, `3.3 V` pull-up) issue.
- **All 6 emitters glow, but cliff error remains:** Check the `3.3 V` phototransistor pull-ups (`J2704-2`, `J2703-2`, `J2703-6`, `J2702-2`, `J2701-2`, `J2701-6`) and `U2701` (`SGM8544` quad op-amp).
- **"Check Dust Bin" error appears:** Run **`T8`** on `J2301` / Dust Cup Hall PCB (`PN 1371624`).

### 5 Common Bench Traps (Save Yourself Hours)
1. **Left and Right IR chains run in OPPOSITE connector order:**
   - **Left:** `+VBAT → J2704-4 → [Front Cliff] → J2704-3 ↔ J2703-8 → [Wall IR] → J2703-7 ↔ J2703-4 → [Side Cliff] → J2703-3 → Q2702 Tab`
   - **Right:** `+VBAT → J2701-8 → [Wall IR] → J2701-7 ↔ J2701-4 → [Side Cliff] → J2701-3 ↔ J2702-4 → [Front Cliff] → J2702-3 → Q2705 Tab`
   - Reading `OL` between `J2704` and `Q2702` is **100% normal**.
2. **`J2701` (Right) has 11 pins — NOT 8:** Pins 9–11 (Yellow/Black/Red) are a separate `5.1 V` auxiliary sensor. Right Wall IR LED is **Pin 8 (White, `+`)** and **Pin 7 (Green, `−`)**.
3. **Run `T4` (Diode Test `▶|`) on the UNPLUGGED wire harness plug:** Probing empty motherboard header pins always reads `OL` because the IR LED is on the sensor cable. Test both polarities (`~1.05–1.35 V` forward, `OL` reversed).
4. **Don't pair underside `TP2747` with `TP2713`:** On a healthy board, the Right twin (`TP2749 ↔ TP2712`) also reads `OL`. Top-side `T1` (`Q2702 Tab ↔ J2703-3`) is a top-layer copper pour.
5. **`T6` reading `OL` with the battery unplugged is normal:** Power MOSFET `Q2502` isolates `+VBAT` when powered off. Confirm `+VBAT` arrival live in **DC Volts (`V⎓`)** at `J2704` Pin 4 (Left) and `J2701` Pin 8 (Right).

### Pinpoint Test Summary (`T1`–`T8`)

| Test | Battery | Mode | Probe Points (Left Side) | Healthy Reading | Working Right Twin |
|---|---|---|---|---|---|
| **T1** | Off | Continuity `•)))` | `Q2702` Tab ↔ `J2703` Pin 3 | `< 1.0 Ω` | `Q2705` Tab ↔ `J2702` Pin 3 |
| **T2** | Off | Continuity `•)))` | `J2704` Pin 3 ↔ `J2703` Pin 8 | `< 1.0 Ω` | `J2701` Pin 3 ↔ `J2702` Pin 4 |
| **T2B** | Off *(if T2 = OL)* | Continuity `•)))` | `TP2734 ↔ TP2731`, `J2704-3 ↔ TP2734`, `J2703-8 ↔ TP2731` | `< 1.0 Ω` | Isolates dead bottom trace vs. dead via barrel |
| **T3** | Off | Continuity `•)))` | `J2703` Pin 7 ↔ `J2703` Pin 4 | `< 1.0 Ω` | `J2701` Pin 7 ↔ `J2701` Pin 4 |
| **T4** | Off + Unplugged | Diode `▶\|` | Unplugged Wall IR plug Pin 8 (Red) → Pin 7 (Black) | `~1.05–1.35 V` fwd, `OL` rev | Unplugged `J2701` Pin 8 (White) → Pin 7 (Green) |
| **T5** | Off | Resistance `Ω` | `Q2702` Emitter (`R2750`/`R2746`) → `J2703` Pin 1 (GND) | `~3.5–3.8 Ω` | `Q2705` Emitter (`R2754\|\|R2755`) → `J2701` Pin 1 |
| **T6** | **Live** | DC Volts `V⎓` | `J2704` Pin 4 → GND | `~14.2–16.3 V` (`+VBAT`) | `J2701` Pin 8 → GND |
| **T7** | **Live** | DC Volts `V⎓` | Walk chain ending at `Q2702` Tab → GND | `~12.2 V` at `Q2702` Tab | `Q2705` Tab → GND (`~12.2 V`) |
| **T8** | **Live** | DC Volts `V⎓` | Dust Cup Hall PCB (`J2301`) `VCC` & `VOUT` → `GND` | `VCC ≈ 5.1 V`; `VOUT ≈ 5.1 V → ~0 V` with magnet | Test both magnet poles on `U1B` |

For complete schematics, pin color charts, and the full 874-part functional map, see [`docs/troubleshooting-guide.md`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/troubleshooting-guide.md).
