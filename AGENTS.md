# AGENTS.md — VisionStitch AI

> Persistent project context. Read fully before every task. If a request conflicts with this file, stop and ask.
> Owner: Anushka Ghosh (solo, CSE AI&ML, The Neotia University). Purpose: Student Innovation Challenge 2026 → pilot → incubation.

## 1. Mission (one sentence)
Take a beginner from **measurements → fit-checked pattern → waste-aware cutting layout → guided sewing with stage photo checks → fit feedback**, for 3 garments, entirely on free tooling.

## 2. Scope
**In MVP (build these):**
1. Garments: **Tote bag, A-line skirt (elastic waist, NO darts/zip), Basic crew-neck T-shirt.**
2. Measurement wizard with validation guardrails (tape-first; photo is NOT an input in MVP).
3. Deterministic parametric pattern engine → SVG (1:1 scale) with seam allowance, grainline, notches.
4. Nesting on user fabric width + % fabric saved vs naive layout + scrap advisor (rule-based).
5. Print-at-home tiled A4/Letter PDF with registration marks and a 5 cm calibration square.
6. Guided assembly: stages, vector diagrams, curated video links (embed/link only, credit source).
7. Stage verification v1 for **ONE garment first (tote), then T-shirt**: see §8.
8. Fit-feedback loop (Tight/Good/Loose → stored offsets).
9. Marketing website + web app in the "red noir" design system (§9).

**Out of MVP (do NOT build; may appear only as a labelled "Roadmap" item):**
- Phone AR cutting projection (deformable-cloth drift makes it unreliable). Allowed only as an *experimental* ArUco-anchored demo page, clearly labelled.
- Arbitrary freehand sketch → pattern generation (unsolved research problem). Allowed: **sketch/photo → garment-type + feature suggestion → pre-selects a template** (Phase 7, optional, only if time).
- 3D draping simulation, size grading, payments, native mobile apps, user-to-user social features.

## 3. Non-negotiable principles
1. **Math by code, AI only personalises.** Every dimension comes from deterministic, unit-tested Python. No LLM/VLM may output a measurement, coordinate, or seam length.
2. **Honest claims.** Banned phrases anywhere in UI/docs/README: "millimetre-accurate", "real-time AR cutting", "universal stitch detection", "sketch to pattern" (unless Phase 7 shipped), any invented statistic, testimonial, customer logo, partner logo or price. Every number shown in the UI must be computed or come from the logged pilot (`docs/PILOT_METRICS.md`). Use placeholders like "—" until measured.
3. **Confidence + manual fallback.** Every AI check returns `{verdict: pass|warn|fail|unsure, confidence, reason_code, hint}`. Below threshold → `unsure` → user can self-confirm with a checklist. Never block the user permanently on an AI verdict.
4. **Privacy by default.** Explicit consent screen before any photo upload; no body photos at all; garment photos stored in a private bucket; delete-my-data button; no photo sent to a third-party API without a per-session opt-in. Align with India's DPDP Act 2023 principles (consent, purpose limitation, deletion).
5. **$0 budget.** Only free tiers / open source. Before adding any dependency, check its licence (MIT/BSD/Apache OK; GPL/AGPL → ask first; "non-commercial" datasets → research-only folder, never shipped).
6. **Tailor sign-off.** Ease tables and drafting formulas live in `services/api/app/data/ease_tables.yaml` and `drafting_notes.md` and carry `status: draft | tailor_approved`. UI shows a "draft block — verify with a toile" notice until approved.
7. **Reproducibility.** Pin versions. Seeds fixed in ML. Every experiment logged in `ml/experiments/EXPERIMENTS.md` with dataset version + split.

## 4. Stack (free tier)
| Layer | Choice | Notes |
|---|---|---|
| Web | Next.js (App Router) + TypeScript + Tailwind + lucide-react | Deploy on Vercel Hobby (non-commercial use only—re-check terms before any commercial launch) |
| API | Python 3.11 + FastAPI + Pydantic v2 | Host on Render/HF Spaces free; **expect cold starts** → show a "waking server" state; pre-warm before demos |
| Geometry | `shapely`, `numpy`, `svgwrite`/`svgpathtools` | Units: **millimetres internally**, convert only at the edge |
| Nesting | `rectpack` first, then `shapely` polygon refinement | Respect grainline (rotation 0°/180° only) |
| PDF | `reportlab` (or PyMuPDF) | A4 + Letter, 10 mm overlap, crop/registration marks |
| DB/Storage | Supabase free (Postgres + private Storage) | Free projects may pause when idle → keep a `scripts/keepalive` note; export backups before demo |
| CV | OpenCV (+ `cv2.aruco`), PyTorch + `timm` for training (Colab/Kaggle), **ONNX Runtime CPU** for inference | |
| VLM fallback (optional) | Gemini/HF free-tier API with strict JSON schema, behind a feature flag, opt-in per session | Never the sole source of a verdict |
| Tests | `pytest`, `hypothesis` (geometry invariants), Playwright (e2e smoke) | |

## 5. Repo layout
```
visionstitch/
  AGENTS.md  README.md  LICENSE  .env.example
  apps/web/                 # Next.js site + app
  services/api/app/
    main.py  routers/  schemas/
    engine/   garments/{tote.py,skirt.py,tshirt.py}  base.py  geometry.py  seam.py
    nesting/  tiler/  scrap/  verify/{classical.py,classifier.py,vlm.py,fusion.py}
    data/ease_tables.yaml  stages.yaml  drafting_notes.md
  services/api/tests/
  ml/  notebooks/  experiments/  datasets/(README only; no raw data in git)
  data/  DATASETS.md  capture_protocol.md
  docs/  PROGRESS.md  PILOT_METRICS.md  ARCHITECTURE.md  IP_NOTES.md  DEMO_SCRIPT.md
  reference/red-noir.html   # user's template (design reference only; do not ship as-is)
```

## 6. Domain spec

### 6.1 Inputs (cm in UI, mm internally; offer inch toggle)
- **Tote:** width, height, depth(gusset), handle length, handle width.
- **Skirt:** waist, hip, hip-depth (waist→hip), skirt length, hem flare preference.
- **T-shirt:** chest, waist(optional), shoulder width, torso length (nape→hem), sleeve length, upper-arm circumference, neck circumference, fit preference (fitted/regular/relaxed).
- Global: fabric width (e.g. 112 cm/44", 152 cm/60"), fabric type (woven/stretch), seam allowance default **15 mm**, hem allowance **30 mm** (editable).

### 6.2 Validation (`engine/validate.py`)
- **Hard limits** (reject with a helpful message): plausible ranges per field (e.g. chest 60–160 cm, waist 45–150, hip 60–170, torso 30–70, sleeve 30–75). Treat as draft; calibrate against ANSUR II percentiles **but note ANSUR II is a US-military sample** — do not treat it as representative of Indian users.
- **Soft warnings** (allow, but ask to re-measure): waist > hip by margin; hip/waist ratio outside ~1.0–1.6; sleeve vs. height/torso ratios; chest < waist; values that look like inches typed as cm.
- Every message must say *how to re-measure* (link to a diagram).

### 6.3 Pattern engine rules
- `Garment.draft(measurements, options) -> list[Piece]`. `Piece` = name, polygon (shapely), `cut_qty`, `on_fold: bool`, `mirror: bool`, `grainline`, `notches`, `seam_edges` (labelled for assembly), `allowances`.
- Seam allowance via shapely `buffer` with mitre joins on straight edges; curves sampled ≥ 1 mm chord error.
- Property tests (hypothesis): no self-intersections; matching seams have equal length within 1 mm (e.g. front/back side seams, sleeve cap vs armscye within documented ease); symmetry for on-fold pieces; area > 0; monotonic scaling with measurements.
- Export: SVG at exact 1:1 mm (`width="{w}mm"`), layers: cut line, seam line (dashed), grainline, notches, labels. Add a golden-file test per garment.
- Block formulas: implement from `drafting_notes.md` (written WITH the tailor). Cross-check geometry against published open-source references (FreeSewing, GarmentCode — study the maths, **do not copy code without checking licence**; Seamly2D/Valentina are GPL → do not copy).

### 6.4 Nesting
- Input: pieces × quantities, fabric width, fabric type, options (`respect_grain=true`, `allow_flip=false` for directional fabric).
- Output: placements, fabric length used, **% saved vs naive row layout** (define "naive" precisely in code and docs), leftover polygons.
- Constraints: grainline parallel to selvedge; on-fold pieces placed at fold edge; 10 mm piece gap.
- Scrap advisor: largest inscribed leftover rectangles → rule table (e.g. ≥ 20×15 cm → pouch/pocket) in `scrap/rules.yaml`.

### 6.5 Tiled PDF
- A4/Letter, 10 mm overlap, row/col labels, alignment marks, **5×5 cm calibration square** + instruction "Print at 100% / Actual size", piece names, cut-qty and grain arrows. Test by re-rasterising and measuring the square (tolerance ±1 mm at 300 dpi).

### 6.6 Assembly stages (`data/stages.yaml`)
- **Tote:** S1 pieces cut & laid out · S2 handles made · S3 handles pinned/sewn to body · S4 side + bottom seams · S5 top hem finished.
- **Skirt:** S1 pieces cut · S2 side seams · S3 waistband casing sewn · S4 elastic threaded · S5 hem.
- **T-shirt:** S1 pieces cut · S2 shoulder seams joined · S3 neckband attached · S4 sleeves attached flat · S5 side/underarm seams · S6 hems.
- Each stage: instruction text, vector diagram, ≤1 curated video link, `expected_state` (see §8), common errors list with `reason_code`s.

## 7. API (REST, JSON, versioned `/v1`)
`POST /v1/validate` · `POST /v1/pattern` · `POST /v1/layout` · `POST /v1/export/pdf` · `GET /v1/garments/{id}/stages` · `POST /v1/verify` (multipart image + garment_id + stage_id + consent flag) · `POST /v1/fit-feedback` · `GET /v1/health`.
All schemas in Pydantic; OpenAPI is the contract; the web client is generated/typed from it.

## 8. Stage verification (the core IP — build in this order, evaluate honestly)
**Capture constraints (UX enforces them):** garment flat on a contrasting plain surface, 4 printed ArUco markers at the corners of a rectangle around the garment (printable "capture frame" PDF), on-screen ghost outline, blur/exposure check before upload. MVP supports solid light fabric + dark contrasting thread.

**Tier 1 — Pattern-derived classical check (no training data needed).**
1. Detect 4 ArUco markers → homography → top-down, mm-scaled image.
2. Segment garment (GrabCut / adaptive threshold on contrasting background).
3. Render the **expected silhouette for this stage from the same pattern geometry** (e.g. after shoulder seams join, front+back form one piece).
4. Compare: IoU, aspect ratio, area ratio, symmetry score, optional Chamfer distance → thresholds from calibration data → `pass/warn/fail/unsure` + reason code. This is the "pattern-derived reference" idea in the pitch; keep it central.

**Tier 2 — Learned stage/error classifier.** EfficientNet-B0 / MobileNetV3 (timm), multi-task: stage (≈5–6 classes) + error flag. Transfer learning, heavy augmentation. **Split by garment build / session — never by image** (leakage inflates accuracy). Report per-class precision/recall, confusion matrix, and calibration (ECE). Export ONNX.

**Tier 3 — VLM fallback (optional, opt-in).** Strict JSON-schema prompt; must cite the `reason_code` vocabulary; result is advisory only.

**Fusion (`verify/fusion.py`):** combine tiers conservatively; disagreement → `unsure`. Log everything (anonymised) for pilot metrics.

**Evaluation must include:** a trivial baseline, ablation of each tier, held-out *sessions* and *lighting conditions*, and failure-case gallery. Claims in the deck must match these numbers.

## 9. Design system — "Red Noir" adapted to VisionStitch
Source: `reference/red-noir.html` (user's Superdesign template). Re-implement in Next.js + Tailwind; do not paste the HTML. Replace Tailwind CDN / Iconify CDN with the npm Tailwind build + `lucide-react`; load fonts with `next/font`.

**Tokens**
- Background `#000`, hero gradient `#1a0505 → #000`; surface `zinc-900/50`; hairlines `white/10`.
- Accent **`#ef233c`** (the "thread"); glow `rgba(239,35,60,.5)`; success `#22c55e`; warn `#f59e0b`.
- Type: **Manrope** (display/headings, tight tracking) + **Inter** (body). Hero 6xl–8xl, section 4xl–5xl.
- Radius: pills for CTAs/nav, `rounded-xl` cards. Subtle grid mask + 2 parallax star layers + a soft red radial glow behind hero.
- Signature components to port: floating pill navbar (blur, border white/10), shiny conic-gradient CTA, "now live" pill badge with ping dot, bento feature grid, full-bleed red band section, gradient-blur top fade, outlined giant footer wordmark.

**Brand adaptation (important)**
- Motif: *thread & stitch.* Dashed stitch-line dividers; hero visual = **a live-generated SVG pattern piece whose seam line animates `stroke-dashoffset` like stitching**, generated by the real API (static fallback if API asleep).
- Hero headline options: "Sew it right the first time." / "From measurements to a finished garment — checked at every stitch." Sub: guided pattern, fabric-saving layout, and stage checks for beginners. CTAs: "Start a project" and "See how it works".
- Sections: Hero → How it works (5 steps: Measure · Pattern · Cut smart · Sew & verify · Reuse & refine) → Bento (Fit-checked patterns, Fabric-saving layout, Stage checks, Printable PDFs, Fit feedback) → **Pilot results band (red full-bleed; shows real numbers or "Pilot running — results soon")** → Garments (Tote · Skirt · T-shirt) → Honest limits ("What it does / doesn't do yet") → Roadmap → FAQ → Footer.
- **Remove from template:** fake testimonial, fake "Integrated with" logos, the $0/$49/$199 pricing. Replace with "Free during the student pilot" and a roadmap note "Plans decided after pilot".
- Footer: University affiliation, project status, privacy/consent link, licence note.

**Quality bar:** mobile-first (people sew with a phone beside them), Lighthouse ≥ 90 perf/a11y/best-practices on landing, WCAG AA contrast (check red-on-black text sizes), `prefers-reduced-motion` disables stars/shimmer/stitch animation, keyboard-focus rings, alt text, no layout shift. Optional: Bengali/Hindi UI strings via i18n scaffolding (English first).

## 10. Agent working protocol
1. Start each task by restating the goal + listing files you'll touch; produce a short plan artifact.
2. Small, reviewable commits. After each phase update `docs/PROGRESS.md` (checklist + what was verified + known gaps).
3. Run tests/linters before claiming done; paste the command + result summary. Never claim a feature works without running it.
4. If you need a human action (tailor input, photographing garments, dataset form, secrets), **stop and list it explicitly** in `docs/HUMAN_TODO.md`.
5. Never fabricate data, citations, metrics, or licences. Unknown → write `TODO(verify)`.
6. Secrets only in `.env`; commit `.env.example`.
7. Prefer boring, readable code; type everything; docstrings on public functions.

## 11. Definition of done (MVP)
Fresh clone → `make dev` runs web+api · all tests green · tote/skirt/T-shirt generate valid SVG, nest, and export a PDF whose calibration square measures 50±1 mm · landing page deployed · tote stage check works with documented metrics · consent + delete-my-data work · `docs/DEMO_SCRIPT.md` reproduces the unedited demo (measure → print → sew wrong → flagged → fix → finish).
