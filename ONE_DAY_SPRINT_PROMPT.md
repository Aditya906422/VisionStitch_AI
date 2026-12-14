# ONE-DAY SPRINT — paste into Antigravity (AGENTS.md must already be in repo root)

```
We have ONE DAY to ship a demo for the Student Innovation Challenge. This prompt OVERRIDES the phase plan in PHASE\_PROMPTS.md and the scope in AGENTS.md §2, but NOT AGENTS.md §3 (honest claims, math-by-code, privacy, $0).

SPRINT SCOPE

ENVIRONMENT: Windows 11, PowerShell. Use Python 3.12 only (create the venv with `py -3.12 -m venv .venv`; do NOT use the system Python 3.15). Node v26 and git are installed. `make` is NOT available: instead of a Makefile, create PowerShell scripts (scripts/dev.ps1, scripts/test.ps1) or npm scripts, and use those wherever the prompt says `make dev` or `make test`. If any package fails to install, stop and tell me the exact error.
Build: tote bag only, end to end → measurements → validated pattern SVG (1:1 mm, seam allowance, grainline, notches) → nested layout on chosen fabric width with "% fabric saved vs naive layout" → tiled A4 PDF with 5 cm calibration square → landing page in Red Noir style.
Only if T1–T6 are fully done and tested: A-line skirt (elastic waist, no darts/zip).
DO NOT build: T-shirt, auth, Supabase, payments, ML training, full multi-stage verification, AR, sketch input, deployment of the API.
Stage verification is limited to ONE narrow prototype: the Stage-1 "cut-check" (T5b). Later stages appear only as a concept card labelled "In design — not implemented." Never display fake AI results, fake metrics, testimonials, logos or prices.

Work in order. After each task: run tests, update docs/PROGRESS.md, then continue. If a task exceeds its time box, ship the simplest correct version and log what was cut in docs/HUMAN\_TODO.md. Ask me only if truly blocked.

T1 (≈45 min) Minimal scaffold: apps/web (Next.js+TS+Tailwind), services/api (FastAPI, /v1/health), Makefile `make dev` + `make test`. Skip CI, pre-commit, licence audit.
T2 (≈90 min) engine/: Piece/Garment base, geometry helpers (mm), validate.py (hard limits + soft warnings per AGENTS.md §6.2), tote.py (body ×2 with gusset/boxed-corner logic or flat-bottom, handles ×2, allowances, grainline, notches), SVG export. Endpoints POST /v1/validate, POST /v1/pattern. pytest + hypothesis: no self-intersection, seam lengths match, SVG width in mm correct, golden SVG.
T3 (≈60 min) nesting/ with rectpack (rotation 0°/180° only, 10 mm gap) + documented naive baseline + % saved + leftover rectangles + 3-rule scrap advisor; tiler/ with reportlab A4 PDF (10 mm overlap, labels, registration marks, 5 cm calibration square). Endpoints POST /v1/layout, POST /v1/export/pdf. Test: calibration square = 50±1 mm at 300 dpi; no overlaps; all pieces within fabric width. Write docs/NESTING\_BENCHMARK.md (tote, 2 fabric widths).
T4 (≈90 min) Landing page, Red Noir per AGENTS.md §9 using reference/red-noir.html (no CDN scripts; lucide-react; next/font Manrope+Inter; reduced-motion respected). Sections: Hero (real SVG from /v1/pattern with animated dashed seam, static fallback) → How it works (5 steps with status chips: Built / In design / Planned) → Bento → Garments (Tote = Built; Skirt/T-shirt = Planned) → "What it does and doesn't do yet" → Roadmap (AR cutting, sketch suggestions, stage verification, pilot) → Team (Anushka Ghosh, Aditya Das — ROLE: TODO(human)) → Footer with University name. Pilot-results band shows "Pilot starts after consent \& approval — no data collected yet."
T5 (≈60 min) /app flow: tote measurements form with live validation → pattern preview → layout preview with % saved → download SVG/PDF. Mobile-first, loading + error states.
T5b (≈120 min, the novelty demo — do it BEFORE T6) Stage-1 "cut-check" prototype, classical CV only, no training data:
- verify/classical.py with OpenCV (opencv-python ≥ 4.7, cv2.aruco). Input: a top-down photo of cut tote pieces laid flat on a dark plain surface, with ONE printed 50 mm ArUco marker visible (add the marker to the tiled-PDF export as a cut-out card; state dictionary + id in docs).
- Steps: detect marker → pixels-per-mm from its side → segment light fabric (Otsu/adaptive threshold, morphology) → find pieces with cv2.minAreaRect → match each to the expected pieces from /v1/pattern (by size/aspect; handle quantities) → report per-piece width/height deviation in mm → verdict pass (≤ 5 mm) / warn (≤ 10 mm) / fail / unsure (marker not found, blur, <contrast, wrong piece count) with reason\_code and a plain-language hint.
- Draw the EXPECTED outline over the photo and the detected outline, label deviations. Return the annotated image.
- Endpoint POST /v1/verify (multipart image + garment\_id=tote + stage\_id=1 + consent=true). Frontend: upload page with the consent gate text from docs/CONSENT\_PLAN.md ("only your own test photos; no people in frame; deleted after the session"), result card, and a "I've checked it myself" manual fallback. Do NOT store images (process in memory, discard).
- Limits to state on the page: assumes a roughly top-down photo; ±5 mm scale uncertainty; one garment, one stage; rectangular pieces only.
- Tests: synthetic images generated by the code (rectangles on dark background + rendered marker) with known deviations; assert measured error ≤ 3 mm on synthetic cases. docs/VERIFICATION\_REPORT.md: method, limits, and a table where I will paste results from MY real test photos (leave real-photo rows as TODO(human); never invent numbers).
- Add `scripts/eval\_cutcheck.py` that runs the checker on a folder of real photos with a CSV of true dimensions and prints mean/max error and verdict accuracy, so I can produce the real numbers myself.

T6 (≈30 min) README with an honest Built / Designed / Planned table, `make demo` instructions, docs/DEMO\_SCRIPT.md (measure → print → cut → sew → finished tote, 3 minutes), docs/CONSENT\_PLAN.md (pilot consent protocol as a DESIGN: purpose, data collected, retention, deletion, no body photos, university approval pending).
T7 (optional, ≈45 min) Skirt, same standard of tests. Mark ease table `status: draft`.

Final deliverable: `git log`, test summary, screenshots (desktop+mobile) in docs/screens/, and a list of everything not done.
```

## Before pasting

* Put `AGENTS.md`, `DATASETS.md` and your template (`reference/red-noir.html`) in the repo.
* Python 3.11, Node LTS and git installed; free Antigravity quota can run out, so keep prompts to this one plus small fixes.
* Deploy only `apps/web` to Vercel; run the API locally for the demo and record a backup video.

