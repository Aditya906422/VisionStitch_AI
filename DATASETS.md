# DATASETS.md — VisionStitch AI

**Bottom line:** no public dataset exists for *your* core task (photos of half-sewn garments at construction stages, with correct/incorrect labels). Public data helps with side-features and sanity checks. Your **self-captured, consented stage dataset is the real asset** (and the stage-verification IP).

Status key: ✅ verified in research for this plan · ⚠️ verify licence/access yourself before use.

## A. Public datasets worth using

| Dataset | Use in VisionStitch | Access / licence notes |
|---|---|---|
| **GarmentCodeData** (ETH Zürich, ECCV 2024) ✅ | Reference sewing patterns + 3D garments, 115,000 samples across tops, shirts, skirts, dresses, etc. Use to **study/cross-check** parametric block structure, seam labelling and panel conventions; optionally to test your SVG/seam parsers. | Project page: igl.ethz.ch/projects/GarmentCodeData; code: github.com/maria-korosteleva/GarmentCode (Python — fits your stack). ⚠️ Read the dataset + code licence before reuse. Synthetic patterns ≠ tailor-approved ease; don't ship as your blocks. |
| **ANSUR II** (US Army anthropometry) ✅ | **Sanity-check ranges and ratios** for the measurement validator: 93 body measures, 4,082 men + 1,986 women, public CSVs (male/female). | openlab.psu.edu/ansur2 (also hosted by the US military health site). ⚠️ **US military sample — not representative of Indian civilians.** Use for plausibility bounds only; document this limitation. Look for Indian/South-Asian anthropometry (e.g. national sizing surveys) and ask your tailor/NIFT-type institutes for ranges. |
| **Fashionpedia** ✅ | Optional Phase-7 feature: garment-type / part (neckline, sleeve, collar…) recognition for *sketch/photo → template suggestion*. ~48k images, 27 categories, 19 parts, 294 attributes. | Annotations CC BY 4.0 (per dataset card); ⚠️ images originate from public sources — read the terms; cite properly. Mirrors on HF (`detection-datasets/fashionpedia`) and CVDF. |
| **DeepFashion2** ✅ | Alternative for garment category + landmarks (491K images, 13 categories). | Requires filling a form to get the unzip password. ⚠️ Typically research-oriented terms — keep it in the research folder, never ship weights trained on it in a commercial product without confirming terms. |
| **SeamSmart** (RWTH Aachen HCI) ✅ | Not a dataset — **prior art/inspiration**: automated seam-allowance assessment from photos, iOS demo code on their GitLab. Cite it; study their criteria for assessing sewing quality. | hci.rwth-aachen.de/sewing-assessment. ⚠️ Check licence before reusing code. |
| **Textile/fabric defect datasets** (TILDA, AITEX, Kaggle fabric-defect sets) ⚠️ | Weak help: fabric *surface* defects, not construction stages. Possibly for pretraining texture robustness. | Not verified in this research — search Kaggle/papers, check licences. |

## B. What does NOT exist publicly (you must create it)
- Photos of garments at **construction stages** (tote/T-shirt) with labels for stage + common errors.
- Beginner-error examples (misaligned sleeve, inside-out seam, skipped hem, twisted handle).
- Any labelled data for "expected pattern-derived silhouette vs real garment photo".

## C. Synthetic data you can generate yourself (Antigravity can write this)
- **Expected-state renders:** from your own pattern geometry, render each stage's flat silhouette (clean mask) → used as the Tier-1 reference and as weak supervision.
- **Photo-realistic augmentation:** perspective warps, brightness/contrast, shadows, blur, background swaps, synthetic wrinkles (displacement maps), thread-colour jitter. Treat synthetic as *augmentation*, never as the test set.
- **Synthetic error injection:** shift/rotate a piece mask, mirror a sleeve, omit a hem line to create "error" masks for Tier-1 threshold calibration — validate against real error photos.

## D. Self-capture protocol (`data/capture_protocol.md`)
**Fabric/materials:** 5 m plain light cotton/muslin (+ a second light colour), contrasting dark thread, plain contrasting table surface (dark board), 4 printed ArUco markers (from the capture-frame PDF), phone on tripod/stack of books.

**Builds:** ≥ 4 complete tote builds and ≥ 3 T-shirt builds; make a mix of **correct** and **deliberately wrong** versions (inside-out seam, misaligned handle, twisted strap, skipped hem, wrong-side sleeve).

**Per stage per build:** ≥ 6 photos: 2 lighting conditions (daylight, warm indoor) × 3 angles (top-down ±10°, 20° tilt, 30° tilt). Include 1–2 cluttered-background shots for robustness (kept as a separate *stress* set).

**Folder + naming:**
```
ml/datasets/stitch_stages_v1/
  raw/{garment}/{build_id}/{stage_id}/{img_id}.jpg     # NOT in git
  meta.csv
  README.md  CONSENT.md  LICENSE.md
```
`meta.csv` columns: `img_id, garment, build_id, session_id, stage_id, label_error(0/1), error_code, lighting, angle_deg, fabric_colour, thread_colour, has_aruco(0/1), capture_device, notes`.

**Splits:** split by **`build_id`/`session_id`**, never random by image (same garment appears in train+test otherwise → fake-high accuracy). Suggested: 60/20/20 by build, plus a separate *stress* set (clutter, patterned fabric, dim light) used only for failure analysis.

**Targets:** ~200–300 labelled images per stage for the first garment (tote), then T-shirt; grow with pilot participants **only with consent**.

**Labelling:** Label Studio (free) or a simple CSV; have a second person (tailor/peer) label ~20% to measure inter-annotator agreement.

**Versioning & privacy:** DVC or a private Drive/Supabase bucket; no faces/bodies in frame; strip EXIF/GPS; consent form (purpose, retention, deletion) for any non-self participant; aligns with DPDP-style consent.

## E. Humans vs Antigravity
| Antigravity can | You must |
|---|---|
| Write download/convert scripts for public sets, loaders, augmentation, training/eval notebooks, labelling CSV tooling, synthetic renders | Sew the garments, photograph stages, label errors, fill gated-dataset forms, get tailor sign-off, collect consent |
| Scaffold `meta.csv` validators and split scripts | Decide licences and what may be shared publicly |

## F. Licence hygiene checklist (before any dataset/model is used)
1. Record dataset, version, URL, licence, date accessed in `docs/LICENSES.md`.
2. Non-commercial/research-only → `ml/research_only/`; never in the deployed model pipeline.
3. Do not redistribute third-party images; store only your own captures in your dataset release.
4. Cite every dataset/paper used (GarmentCodeData, ANSUR II, Fashionpedia, DeepFashion2, SeamSmart if referenced).
