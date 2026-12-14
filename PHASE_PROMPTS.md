# VisionStitch AI — Antigravity Phase Prompts

**How to use (important):** don't paste everything at once. Large one-shot builds drift and quietly skip hard parts.
1. Create the repo folder, drop in `AGENTS.md`, `DATASETS.md`, and your template as `reference/red-noir.html`.
2. Open the folder in Antigravity (Agent Manager). `AGENTS.md` at the project root is loaded as persistent project context.
3. Paste **Kickoff**, review the plan it produces, then run phases one at a time. Review each phase's artifact + `docs/PROGRESS.md` before moving on.
4. Anything marked **HUMAN** is yours: the agent must stop and list it in `docs/HUMAN_TODO.md`.

---

## KICKOFF (paste first)

```
You are the lead engineer on VisionStitch AI. Before writing code:
1. Read AGENTS.md and data/DATASETS.md completely, and open reference/red-noir.html for design reference only.
2. Produce a plan artifact: architecture diagram (text/mermaid), the phase breakdown P0–P7 below with risks, and a list of every assumption you are making. Flag anything in AGENTS.md that seems infeasible or contradictory.
3. Create docs/PROGRESS.md and docs/HUMAN_TODO.md.
Do NOT start implementing. Wait for my approval of the plan.
Hard rules: AGENTS.md §3 (honest claims, math-by-code, privacy, $0, tailor sign-off) override any convenience.
```

---

## P0 — Scaffold & tooling
```
Implement Phase P0 from the plan.
- Monorepo per AGENTS.md §5. Next.js (TS, Tailwind, App Router) in apps/web; FastAPI (Pydantic v2) in services/api with /v1/health.
- Makefile: `make dev` (both servers), `make test`, `make lint`. pre-commit (ruff, black, eslint, prettier). GitHub Actions: lint + tests.
- .env.example, LICENSE placeholder (ask me which licence), README skeleton, docs/ARCHITECTURE.md, docs/IP_NOTES.md (empty headings: copyright, trade secret, patent assessment, dataset consent, third-party licences).
- Add a licences audit script that lists every dependency + licence into docs/LICENSES.md.
Acceptance: fresh clone → `make dev` serves both; CI green; `docs/PROGRESS.md` updated.
```

## P1 — Deterministic geometry core
```
Implement Phase P1: pattern engine for Tote → Skirt → T-shirt (in that order, each fully tested before the next).
- engine/base.py (Piece, Garment), geometry.py (mm units, shapely helpers), seam.py (allowances, notches), validate.py (hard limits + soft warnings per AGENTS.md §6.2).
- data/ease_tables.yaml and data/drafting_notes.md: write DRAFT formulas with `status: draft`. Where a formula needs tailor judgement, write `TODO(tailor)` and use a conservative placeholder — do not invent silently. Cite which open-source reference (FreeSewing/GarmentCode docs) you cross-checked, with licence noted; no copied code.
- SVG export 1:1 mm with layers (cut, seam dashed, grain, notches, labels).
- Tests: hypothesis property tests + golden SVG per garment; seam-length matching tests.
- Endpoints: POST /v1/validate, POST /v1/pattern.
HUMAN: I will review formulas with a tailor; list the questions to ask them in docs/HUMAN_TODO.md.
Acceptance: all tests green; 3 sample SVGs in docs/samples/; PROGRESS.md lists known gaps.
```

## P2 — Nesting, PDF tiling, scrap advisor
```
Implement Phase P2 per AGENTS.md §6.4–6.5.
- nesting/: rectpack baseline then shapely refinement; grain-aware; on-fold handling; leftover polygons.
- Define "naive layout" precisely (single-row-per-piece-group in cut order) and document it; report % fabric saved vs naive.
- scrap/: rule-based advisor from scrap/rules.yaml.
- tiler/: A4/Letter PDF with 10 mm overlap, labels, registration marks, 5 cm calibration square.
- Endpoints: POST /v1/layout, POST /v1/export/pdf.
- Tests: no overlaps, all pieces inside fabric width, calibration square measures 50±1 mm after rasterising at 300 dpi.
Acceptance: benchmark table (3 garments × 2 fabric widths) in docs/NESTING_BENCHMARK.md.
```

## P3 — Design system + marketing website
```
Implement Phase P3: the public website.
- Read AGENTS.md §9. Re-implement the Red Noir style from reference/red-noir.html in Next.js + Tailwind (no CDN scripts). Port: floating pill navbar, shiny conic CTA, ping-dot badge, bento grid, red full-bleed band, gradient-blur header, outlined footer wordmark, parallax stars (disabled under prefers-reduced-motion).
- Build tokens in tailwind.config + a /design page showing every component.
- Landing page sections exactly as in AGENTS.md §9 (Hero → How it works → Bento → Pilot results band → Garments → Honest limits → Roadmap → FAQ → Footer). Hero visual = real SVG from /v1/pattern with animated dashed seam; static fallback if the API is asleep.
- REMOVE all fake testimonials, logos, prices. Pilot band shows "—" until docs/PILOT_METRICS.md has data.
- Pages: /, /how-it-works, /garments, /privacy (consent explainer), /about (university, status, honest limits).
Acceptance: Lighthouse ≥ 90 (perf, a11y, best practices) on mobile emulation, AA contrast, reduced-motion verified, screenshots of desktop+mobile saved to docs/screens/.
```

## P4 — Web app: measure → customise → layout → export
```
Implement Phase P4: /app flow, mobile-first.
1. Garment picker → 2. Measurement wizard (illustrated step-by-step, inch/cm toggle, live validation messages from /v1/validate, "how to re-measure" diagrams) → 3. Customiser (fit preference, seam/hem allowance, fabric width) → 4. Pattern preview (pan/zoom SVG) → 5. Nested layout preview with "% fabric saved" + scrap suggestions → 6. Download SVG / tiled PDF / capture-frame PDF.
- Show the "draft block — verify with a toile" notice while ease status != tailor_approved.
- State via URL/param + server; no localStorage requirement. Loading + cold-start ("server waking up") states. Empty/error states for every call.
- Playwright e2e: full happy path for each garment.
Acceptance: e2e green; usable one-handed on a 375 px viewport.
```

## P5 — Guided assembly + capture UX
```
Implement Phase P5.
- data/stages.yaml per AGENTS.md §6.6 with instruction text, common errors (reason_code vocabulary), and curated video LINKS (link out with credit; leave `TODO(human: pick videos)` where unknown — do not invent URLs).
- Generate per-stage SVG diagrams from the real piece geometry (highlight the seams to be joined at that stage).
- Step-by-step guide UI with progress, checklist self-confirm, and "I'm stuck" help.
- Capture screen: getUserMedia camera, ghost outline overlay of the expected stage, blur + exposure check, ArUco-frame detection indicator (use opencv.js or server-side), consent gate (AGENTS.md §3.4).
- Generate printable capture-frame PDF with 4 ArUco markers (state dictionary + marker size in docs).
Acceptance: complete the tote guide end-to-end on a phone; camera works over HTTPS.
```

## P6 — Verification pipeline (Tier 1 → 2 → fusion)
```
Implement Phase P6 per AGENTS.md §8. Tote first.
- verify/classical.py: ArUco homography → segmentation → expected-silhouette rendering from pattern geometry → metrics → verdict with reason codes. Calibrate thresholds from data in ml/datasets (HUMAN supplies photos per data/capture_protocol.md; until then use synthetic renders + clearly-labelled mock fixtures and say so).
- ml/: dataset loader with session-level splits, augmentations (flip, brightness, perspective, synthetic folds), timm EfficientNet-B0/MobileNetV3 multi-task training notebook for Colab/Kaggle, ONNX export, evaluation notebook (per-class P/R, confusion matrix, ECE, failure gallery) and a trivial baseline.
- verify/classifier.py (ONNX Runtime CPU), verify/fusion.py, optional verify/vlm.py behind a flag + per-session opt-in.
- POST /v1/verify; frontend result card: verdict, confidence, highlighted region if available, corrective hint, and "I've checked it myself" fallback.
- Log anonymised outcomes for pilot metrics.
HUMAN: capture and label images (≥ 200–300 per stage target across ≥ 4 sessions); never commit raw images.
Acceptance: docs/VERIFICATION_REPORT.md with honest metrics on held-out sessions + known failure modes. Do not tune on the test set.
```

## P7 — Fit loop, accounts, pilot tooling, deploy
```
Implement Phase P7.
- Supabase auth (email magic link) + profiles; consent records; private image bucket; "delete my data" endpoint + UI.
- Fit-feedback form (Tight/Good/Loose at chest/waist/length) → stored linear offsets applied to the next draft; show the applied offset transparently.
- Pilot instrumentation: time per stage, errors flagged/fixed, fabric saved, pre/post fit satisfaction (1–5), SUS usability survey → export CSV to compute docs/PILOT_METRICS.md. Admin-only page, no PII in exports.
- Deploy: web→Vercel, API→Render/HF Spaces; document cold-start mitigation and a local-demo fallback (`make demo`).
- Docs: README (honest feature table: Built / Experimental / Roadmap), docs/DEMO_SCRIPT.md, docs/IP_NOTES.md filled with what exists (code, templates, dataset, ease tables) and open questions for the University IP cell.
- OPTIONAL (only if everything above is done): sketch/photo → garment-type + feature suggestion that pre-selects a template (train/evaluate on Fashionpedia-derived subsets; label as "suggestion").
Acceptance: deployed URLs in README; DEMO_SCRIPT reproduces the full journey; PROGRESS.md shows every AGENTS.md §11 item ticked or explicitly deferred.
```

---

## Reusable follow-up prompts
- **Audit:** `Review the repo against AGENTS.md §3 and §11. List every violation (banned claims, fabricated numbers, missing tests, licence risks). Fix or log in HUMAN_TODO.md.`
- **Bug loop:** `Reproduce this bug with a failing test first, then fix, then show the test passing.`
- **Honesty pass before demo:** `Search UI, README and docs for any claim, number, logo or testimonial not backed by code or docs/PILOT_METRICS.md and list them.`
