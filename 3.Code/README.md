# HEPHAESTUS — Offline AR Maintenance System for Meta Quest 3

HEPHAESTUS is a mixed-reality maintenance assistant for military workshops. The
technician wears a Meta Quest 3, scans a QR code on the equipment and sees — anchored on
the real item — the equipment card, a digital twin with the faulty subsystem highlighted,
a step-by-step repair guide, the relevant technical-manual page, the work folder
(repair register, work order, materiel request) and the inspection checklist.
Everything runs **on the headset, without network or cloud**.

> Release **1.0.0** · Unity 2022.3.62f3 (URP) · Meta XR SDK / MRUK · SQLite · Android

## Features
- **Sign-in with QR credential**, access levels, gate lock-out (5 invalid cards / 2 min → 30 s)
- **Control Center**: open work, fleet readiness, next step, scanner, notifications, approvals, manuals
- **Equipment card** anchored on the QR marker; multi-marker selection by gaze score
- **Digital twin** with fault zone; left trigger brings it near, stick rotates / zooms
- **Repair guide** with safety step, drawings, tools, warnings; **PDF manuals** in-app (Android PdfRenderer)
- **Work folder**: repair register · work order · materiel request (H12) with per-item status
- **Inspection checklist** and **approval signed with credential**, enforced in logic
- **Three equipment families** (vehicles, aircraft with ATA chapters, weapons) on one data model
- **Excel exchange** (`.xlsx` over USB), all-or-nothing import, self-contained XLSX engine
- **Bilingual** Greek / English, live switch

## Hardening (v33–v34)
| Area | Mechanism |
|---|---|
| Data | `PRAGMA quick_check` before open, 3 rotating backups, auto-restore, WAL, transactions |
| Access | No write without session, `AccessPolicy` checks, credential codes never logged |
| Audit | `Logs/audit.csv` (sign-in/out, rejections, lock-outs, approvals, checklist points) |
| Guardian | One main view at a time, lost-user recovery (40 s), safe reset on exception burst |
| Diagnostics | On-device panel (long-press the bulb / F11 in Editor) |
| Testing | Smoke test **31/31 PASS** (F12 in Editor) · 20-minute soak test on headset |

## Repository layout
```
Assets/
  Scripts/      runtime code (Auth, Database, DataExchange, DigitalTwin, Spatial, UI, Diagnostics, …)
  Editor/       setup tools (HUD builder, seed data, release archiving, smoke test hooks)
  Shaders/
Packages/       Unity package manifest
ProjectSettings/
```

## Getting started
1. Install **Unity 2022.3.62f3** with Android Build Support.
2. Clone the repository and open the folder with Unity Hub (packages resolve from `Packages/manifest.json`).
3. Import the **Meta XR All-in-One SDK** if Unity does not resolve it automatically.
4. Add the local-only content (not in git): 3D models in `Assets/Models/`, PDF manuals in
   `Assets/StreamingAssets/`, fonts in `Assets/Fonts/`, `sqlite3` native plugins in `Assets/Plugins/`.
5. Run the setup tool from the Editor menu to build the HUD, then **File → Build And Run** to the Quest 3.
6. Editor test keys: F10 laser probe · F11 diagnostics · F12 smoke test.

## Demo data
Seed data, personnel and access codes in this repository are **fictitious demo values**.
Replace them with authorised data before any use.

## Status and limitations
Proof of concept, not an operationally certified system. Content is indicative; a security
review, authorised manuals and a quantitative user study are required before operational use.

## Author
Sotirios Vasdekis — 301 Base Factory, Hellenic Army Technical Corps.
Paper: *HEPHAESTUS: An Offline Augmented-Reality System for Military Materiel Maintenance on
a Commercial Head-Mounted Display*, ICMCIS 2027.

## License
Choose a license before publishing (see `NOTICE.md` for third-party terms).
