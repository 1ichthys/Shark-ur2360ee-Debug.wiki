# How I Fixed Mine (Solved Case Study)

This walkthrough documents the real repair that led to building the Shark UR2360EE workbench. Use it to compare what a real fault looks like against a healthy Right-side reference chain.

> [!NOTE]
> The machine-readable readings from this repair are archived in [`docs/reference/case-study-test-log.json`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/reference/case-study-test-log.json) and [`docs/reference/case-study-readings.xlsx`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/reference/case-study-readings.xlsx). Your own live measurements belong in `board-model/test_log.json`.

---

## 1. The Symptoms

- My Shark UR2360EE kept **spinning in circles** and stopping with a **false cliff sensor error**.
- Checking the infrared emitters with a **smartphone camera** while powered on revealed:
  - **Right side (`J2701` / `J2702` / `Q2705`):** all 3 IR LEDs glowing normally.
  - **Left side (`J2703` / `J2704` / `Q2702`):** Front Cliff, Side Cliff, and Wall IR LEDs were **all completely dark**.
- Replacing the entire cliff-sensor harness ring did **not** fix the issue — proving the problem was on the motherboard itself.
- Flipping the board over exposed a small **liquid-corrosion puddle** directly under `J2703`, `J2704`, and `Q2702`: `TP27` (GND) stayed shiny silver (cathodically protected), while the surrounding `+12–16 V` pads and vias (`TP2513`, `TP2731`, `TP2734`, `TP2713`, `TP2726`, `TP2727`, `TP2747`, `TP2750`) were blackened and crusted.

| Left Side Connectors (`J2301`, `J2703`, `J2704`) | Working Right Side Reference (`J2701`, `J2702`) |
|---|---|
| ![Left connectors J2301 J2703 J2704](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/left-connectors-j2301-j2703-j2704.jpg) | ![Right connectors J2701 J2702](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/right-connectors-j2701-j2702.jpg) |

---

## 2. Narrowing It Down (Comparing Left vs. Right)

Because the Left and Right sides are electrically identical mirrored circuits, comparing measurements side-by-side ruled out almost everything quickly:

- **Power & logic rails good:** Ground continuity was solid on all connectors; `3.3 V` pull-ups were present on all phototransistor lines; `5.1 V` was present on `J2301` and `J2701` Pins 9 & 11.
- **Constant-current drivers good on both sides:**
  - Current-sense resistors `R2746 || R2750` (Left) and `R2754 || R2755` (Right) both measured **`3.5 Ω`** (`7R50 || 7R50 = 3.75 Ω`).
  - Driver transistors `Q2702` (Left) and `Q2705` (Right) diode-tested identically within `0.002 V` (`B→C 0.648 V`, `B→E 0.649 V`).
- **The smoking gun — powered `Q2702` vs. `Q2705` Tab voltage:**
  - **Right (`Q2705`, working):** Tab = **`12.2 V`** (`16.3 V − 3 × ~1.35 V` LED drops).
  - **Left (`Q2702`, dark):** Tab = **`0.067 V` to `0.5 V`** — no current was reaching the bottom of the 3-LED series string.
- **Live voltage walk (`+VBAT = 16.3 V`):**
  - `J2704` Pin 4 had full battery voltage (`~16.0 V`) — power was arriving at the start of the Left chain.
  - `J2704` Pin 3 sat steadily around `15.38 V`.
  - **`J2703` Pin 8 jumped erratically between `16.2 V` and `~0 V`** — pointing directly at **Hop 2 (`J2704` Pin 3 ↔ `J2703` Pin 8)**.

---

## 3. Pinpoint Probe Results (`T1`–`T8`)

With the battery unplugged (except live checks `T6`–`T8`), walking the `T1`–`T8` probe plan isolated the exact open connection:

| Test | What Was Probed | My Reading | Outcome & Notes |
|---|---|---|---|
| **T1** | `Q2702` Tab ↔ `J2703` Pin 3 | **`0 Ω`** | **PASS** — Hop 4 runs on a top-layer pour and was intact. |
| **T2** | **`J2704` Pin 3 ↔ `J2703` Pin 8** | **`OL`** | **FAULT FOUND** — Hop 2 completely open! |
| **T2B (bottom track)** | `TP2734` ↔ `TP2731` | **`0 Ω`** | Bottom copper track between `TP2734` and `TP2731` survived intact. |
| **T2B (via check)** | `J2704-3 ↔ TP2734` = **`0 Ω`**<br>**`J2703-8 ↔ TP2731` = `OL`** | **`0 Ω` / `OL`** | **EXACT ROOT CAUSE:** Plated via barrel directly under **`J2703` Pin 8** (`TP2731`/`TP2513`) corroded open! |
| **T3** | `J2703` Pin 7 ↔ `J2703` Pin 4 | **`0 Ω`** | **PASS** — Hop 3 intact. |
| **T4** | Unplugged Wall IR plug (`PN 1371623`, Pin 8 Red → Pin 7 Black) | **`> 1.0 V` fwd** | **PASS** — Left Wall IR LED healthy. *(Initial false `OL` happened before checking `J2701` Pin 8/7 instead of auxiliary pins 10/11.)* |
| **T5** | `R2750` / `Q2702` Emitter → `J2703` Pin 1 (GND) | **`0 Ω`** (GND end) / **`3.5 Ω`** (Emitter) | **PASS** — Emitter shunt to GND healthy. |
| **T6** | `C2505 (+)` → `J2704` Pin 4 (battery out) | `OL` | Normal off-state (`Q2502` isolates rail unpowered; `+16.0 V` already verified live). |
| **T7** | `Q2702` Tab → GND (live, pre-fix) | **`0.067 V`** | Confirmed zero chain current reaching `Q2702` Tab before repair. |
| **T8** | Dust Cup Hall PCB (`PN 1371624`, `J2301`, live) | **`VCC ≈ 5 V`**, **`VOUT ≈ 5 V`** | Sensor electrically healthy; PCB had slipped out of alignment in its chassis pocket. |

![Left Wall IR PCB PN 1371623](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/left-wall-ir-pcb-pn1371623.jpg)

---

## 4. Fix #1 — Restoring All 6 IR Emitters (One Jumper Wire)

Instead of trying to rebuild or solder onto corroded underside pads, I bypassed the dead via cleanly on the **top side** of the board:

1. **Cleaned the corrosion** underneath `J2703`/`J2704` with 91%+ isopropyl alcohol and let it dry completely.
2. **Soldered one short insulated 30 AWG jumper wire** on the top side directly from **`J2704` Pin 3** to **`J2703` Pin 8** (bypassing `TP2734`, `TP2513`, and the corroded via barrel at `TP2731`):

   ![Mock diagram of the top-side 30 AWG jumper soldered between J2703 Pin 8 and J2704 Pin 3](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/left-connectors-jumper-mock.jpg)

3. **Ran a pre-power continuity check (battery still unplugged):**
   - `J2704` Pin 3 ↔ `J2703` Pin 8: **`< 1 Ω`** (solid!)
   - Jumper ↔ every adjacent pin & `GND`: **`OL`** (no shorts or solder bridges).
4. **Reconnected the battery and powered on:**
   - Checked with a smartphone camera — **all 6 IR cliff & wall emitters immediately lit up brightly!**
   - The false cliff error disappeared completely.

---

## 5. Fix #2 — Catching a "Check Dust Bin" Error Before Reassembly

During open-bench testing right after the IR repair, the vacuum threw a **"Check Dust Bin"** error. Because the Dust Cup Hall connector (`J2301`) sits right next to `J2703`, I checked it before closing the case:

1. Probed the **Dust Cup Hall PCB (`PN 1371624`)** live in DC Volts (`V⎓`) — **`VCC ≈ 5 V`** and **`VOUT ≈ 5 V`**, toggling cleanly when tested with a magnet near `U1B`.
2. That proved the board, wiring, and Hall IC were all fine — the Hall PCB simply wasn't seated flush in its plastic chassis pocket next to the dust-bin magnet.
3. **Reseated the Hall PCB** firmly in its pocket, slid the dust bin in, and the error cleared immediately.

| Dust Cup Hall PCB (`PN 1371624`) | Test Pads (`VCC`, `VOUT`, `GND`) & `U1B` |
|---|---|
| ![Dust Cup Hall PCB label PN 1371624](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/dust-cup-hall-pcb-label.jpg) | ![Dust Cup Hall PCB pads](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/dust-cup-hall-pcb-pads.jpg) |

---

## Final Result

- **All 6 IR emitters** (Left & Right Front Cliff, Side Cliff, and Wall IR) working with full stair/drop protection intact.
- **Dust bin detection** working cleanly.
- **Total parts cost for the fix:** a few centimeters of insulated 30 AWG wire and isopropyl alcohol.
