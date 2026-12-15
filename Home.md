# Shark UR2360EE Repair Workbench Wiki

Welcome to the wiki for the **Shark UR2360EE / Matrix / Lidar Matrix Pro** motherboard (`SNLDAREZPLM021.PCBDOC`) interactive diagnostic workbench.

![2D board map with the probe plan and component readings alongside the board photo](https://raw.githubusercontent.com/1ichthys/Shark-ur2360ee-Debug/main/docs/reference/photos/2D.jpg)

## Wiki Pages

- **[Install Paths](Install-Paths)** — Step-by-step setup for **Adom Hydrogen** (with live `/3d` probe guide), **Standalone** (Windows, macOS, Linux — zero extra packages), rebuilding the 3D GLB, and using the repo with any AI assistant.
- **[Troubleshooting](Troubleshooting)** — Fixes for server/Python errors, port `8842` conflicts, missing `/3d` viewer bundle, plus the board-level safety checklist, `T1`–`T8` quick reference, and common bench traps.
- **[How I Fixed Mine](How-I-Fixed-Mine)** — Complete walkthrough of the original solved repair: diagnosing three dark left-side IR emitters down to one corroded via under `J2703` Pin 8, fixing it with a single 30 AWG top-side jumper wire, and resolving a false dust-bin error on `J2301`.

## Key Files in the Repository

- [`README.md`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/README.md) — Quick-start overview.
- [`docs/troubleshooting-guide.md`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/troubleshooting-guide.md) — Full hardware manual: safety rules, multimeter setup, IR series-chain schematics, `T1`–`T8` probe table, and component block map.
- [`AGENT_GUIDE.md`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/AGENT_GUIDE.md) — Playbook and bench traps for AI debugging assistants.
- [`docs/reference/case-study-test-log.json`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/reference/case-study-test-log.json) & [`docs/reference/case-study-readings.xlsx`](https://github.com/1ichthys/Shark-ur2360ee-Debug/blob/main/docs/reference/case-study-readings.xlsx) — Archived known-good vs. fault measurements from the solved repair.
