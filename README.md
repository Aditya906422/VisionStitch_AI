# VisionStitch AI

> **Mission:** Take a beginner from **measurements → fit-checked pattern → waste-aware cutting layout → Stage-1 cut verification → guided sewing**, on free open-source tooling.  
> **Context:** Student Innovation Challenge 2026 · The Neotia University.

---

## Status: Built / Designed / Planned

| Capability | Status | Details |
|---|---|---|
| Tote bag parametric pattern engine (1:1 mm SVG) | **Built** | Body ×2 (boxed-corner or flat) + Handles ×2, seam/hem allowances, grainline, notches |
| Measurement validation (hard limits + soft warnings) | **Built** | `POST /v1/validate` with re-measurement hints |
| Grain-preserving nesting + `% saved` + scrap advisor | **Built** | `rectpack` (0°/180°, 10 mm gap) vs. naive row baseline (`docs/NESTING_BENCHMARK.md`) |
| Tiled A4 PDF export + 50×50 mm calibration square | **Built** | 10 mm overlap, corner crosshairs, 50 mm ArUco marker card (`DICT_4X4_50`, ID=0) |
| Red Noir landing page & `/app` tote builder | **Built** | Next.js App Router + Tailwind + `lucide-react` + `next/font` |
| Stage-1 "Cut-Check" classical CV prototype | **Built (Prototype)** | OpenCV + ArUco top-down check (`pass`/`warn`/`fail`/`unsure`) + manual fallback |
| Pilot consent protocol | **In design** | `docs/CONSENT_PLAN.md` (awaiting university approval; no data collected yet) |
| Stages S2–S5 sewing verification & ML classifier | **Planned** | Deferred until consented build-split dataset is collected |
| A-line skirt & Basic crew-neck T-shirt | **Planned** | Queued after tote pilot & tailor sign-off |

---

## Quick Start (Windows 11 PowerShell, Python 3.12)

1. **Create & activate Python 3.12 venv (already set up if following sprint):**
   ```powershell
   & "C:\Users\adiit\AppData\Local\Programs\Python\Python312\python.exe" -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r services\api\requirements.txt
   ```
2. **Install web dependencies:**
   ```powershell
   Set-Location apps\web
   npm install
   ```
3. **Run API + Web together:**
   ```powershell
   .\scripts\dev.ps1
   ```
   - Web: `http://localhost:3000` (Builder: `/app`, Cut-Check: `/app/verify`)
   - API: `http://127.0.0.1:8000` (Health: `/v1/health`, Docs: `/docs`)
4. **Run all tests & checks:**
   ```powershell
   .\scripts\test.ps1
   ```

---

## Stage-1 Cut-Check Marker & Evaluation
- **ArUco Dictionary:** `cv2.aruco.DICT_4X4_50`, **Marker ID:** `0`, **Physical Size:** `50 × 50 mm` (included as a cut-out card on Page 1 of the exported PDF).
- To evaluate on your own real photos:
  ```powershell
  .\.venv\Scripts\python.exe scripts\eval_cutcheck.py --images path\to\photos --csv path\to\labels.csv
  ```
  See [VERIFICATION_REPORT.md](docs/VERIFICATION_REPORT.md).
