# Model Insights — Preprocessing Visualization & UI Upgrade Plan

**Scope:** Admin panel only (`serpant-fe/src/features/admin/**`) + read-only backend artifacts for admin (`serpant-be/app/**`).
**Date:** 2026-12-01
**Predecessor:** `plan/MODEL_INSIGHTS_PAGE_PLAN.md`-style work already delivered: `GET /admin/model/insights`, `/admin/model`, `/admin/model/evaluation`.
**Status:** Plan only — no implementation in this task.

---

## 1. Goal

Add an admin-only **image preprocessing visualization** that walks one real dataset image through every step the served MobileNetV2 classifier applies, and upgrade the **Model insights** screens from plain fact tables into a dashboard-grade UI.

Deliverables:

1. A new `Preprocessing` section under Model insights showing, for a chosen dataset sample:
   - source image and its file facts (dimensions, format, size, EXIF orientation),
   - EXIF transpose → RGB → bilinear resize → float32 `[0, 255]` model input,
   - the model-embedded rescaling (`x / 127.5 - 1`) and its `[-1, 1]` range,
   - training-only augmentation previews (rotation, translation, horizontal flip),
   - side-by-side before/after and a pixel-level range/stats readout.
2. More powerful Model insights UI without new frontend dependencies:
   - KPI strip, pipeline overview, dataset composition bars, quality flags,
   - consistent tab navigation across Overview / Preprocessing / Evaluation,
   - accessible, responsive, reduced-motion friendly.

---

## 2. Current State (verified)

| Piece | Reality |
|---|---|
| Serving decode | `serpant-be/app/services/images.py::decode_upload` — JPEG/PNG only, first frame, `ImageOps.exif_transpose`, `convert("RGB")`, Pillow **bilinear** resize to `(224, 224)`, `float32` pixels in `[0, 255]`. |
| Model rescaling | Embedded in the model graph: MobileNetV2 path uses `Rescaling(1/127.5, offset=-1)` → `[-1, 1]`. Serving code must not rescale. Custom path uses `x / 255`. |
| Training augmentation | Embedded layers in `ml/model.py`: `RandomRotation(20/360)`, `RandomTranslation(0.1, 0.1)`, `RandomFlip("horizontal")`; applied **only during training**, not at serving. |
| Bundle metadata | `models/mobilenetv2-clean/metadata.json` + `preprocessing.json` + `class_names.json`. Contains image size, rescaling formula, augmentation note — but **no augmentation parameters and no dataset path**. |
| Dataset | `dataset-clean/{train,valid,test}/<class>/<sha256>.jpg`, snake_case class dirs matching bundle class names. 1358 train / 170 valid images in the current run. |
| Config | `DATASET_PATH` already exists in `app/config.py` (default `../dataset`); `MODEL_DIR` and `RESULTS_PATH` exist. `requirements.txt` has **no PyYAML**, so `config.yaml` must not be parsed at runtime. |
| Admin auth | Bearer token only. Browser `<img src>` cannot attach `Authorization`, so stage images must be delivered as **base64 data URIs inside the JSON response** (or blob-fetched and wrapped in object URLs). |

**Implication:** stage images are produced server-side with Pillow (already a backend dependency). No new dependency is required, and the public prediction contract stays untouched.

---

## 3. Feature Design

### 3.1 Pipeline stages to visualize

| # | Stage | Implementation | Notes shown in UI |
|---|---|---|---|
| 1 | Source file | Read bytes from dataset path | Filename, format, bytes, width × height |
| 2 | EXIF transpose | `ImageOps.exif_transpose` | Orientation tag, whether pixels actually changed |
| 3 | RGB conversion | `.convert("RGB")` | 3 channels, first animation frame only |
| 4 | Resize | Pillow bilinear to bundle `image_size` | Target 224 × 224, "no crop" |
| 5 | Model input | `np.asarray(..., float32)` | `[0, 255]`, `float32`, shape `(H, W, 3)` |
| 6 | Embedded rescaling | Not applied in code — shown as formula/preview | `x / 127.5 - 1` → `[-1, 1]`, embedded in bundle |
| 7 | Training augmentation | Pillow approximations of the Keras layers | Explicitly labelled **training only / illustrative** |

For stage 6, the preview maps `[-1, 1]` back to a displayable 8-bit image so the effect of contrast normalization is visible; the actual tensor values are summarized, not sent.

Augmentation previews: 3 seeded variants (rotation ≈ ±20°, translation ≈ ±10%, horizontal flip) using Pillow `rotate` / `affine` / `transpose`. Because the preview is not bit-identical to Keras random layers, the UI carries a "training-time preview" badge.

### 3.2 Dataset sample selection

- Split selector: `train` / `valid` / `test` (only folders that exist are offered; default `valid`).
- Class selector: bundle `class_names` (ordered as exported; excluded if no folder in that split).
- Sample pager: `index` with previous/next and "random", wrapping inside `available_count`.
- Deterministic order: sorted filenames, so repeated requests return the same sample for the same index.

### 3.3 Backend API (admin-only)

New endpoints, both behind `verify_admin_bearer`, both `Cache-Control: no-store`:

**`GET /admin/model/preprocessing-sample?split=valid&class=cobra&index=0`**

```jsonc
{
  "run_id": "mobilenetv2-clean",
  "split": "valid",
  "class_name": "cobra",
  "index": 0,
  "available_count": 24,
  "file_name": "5e1b…b692.jpg",
  "dataset_label": "dataset-clean",       // basename only, never the absolute path
  "source": {
    "format": "JPEG",
    "bytes": 184233,
    "width": 1024,
    "height": 768,
    "exif_orientation": 1,
    "exif_transposed": false
  },
  "image_size": [224, 224],
  "rescaling": "x / 127.5 - 1",
  "stages": [
    { "id": "source",            "image": "data:image/jpeg;base64,…", "width": 1024, "height": 768, "note": "original" },
    { "id": "exif_rgb",          "image": "data:image/jpeg;base64,…", "width": 1024, "height": 768, "note": "EXIF + RGB" },
    { "id": "resize",            "image": "data:image/jpeg;base64,…", "width": 224,  "height": 224, "note": "bilinear, no crop" },
    { "id": "model_input",       "image": "data:image/jpeg;base64,…", "width": 224,  "height": 224, "note": "float32 [0,255]" },
    { "id": "model_rescaling",   "image": "data:image/jpeg;base64,…", "width": 224,  "height": 224, "note": "[-1,1] preview" }
  ],
  "pixel_stats": {
    "model_input": { "min": 0.0, "max": 255.0, "mean": 118.42, "std": 51.07 },
    "rescaled":    { "min": -1.0, "max": 1.0, "mean": -0.0712, "std": 0.4006 }
  },
  "augmentation": {
    "training_only": true,
    "approximate": true,
    "parameters": { "rotation_range": 20.0, "width_shift_range": 0.1, "height_shift_range": 0.1, "horizontal_flip": true },
    "samples": [
      { "id": "rotate", "image": "data:image/jpeg;base64,…", "label": "rotation" },
      { "id": "shift",  "image": "data:image/jpeg;base64,…", "label": "translation" },
      { "id": "flip",   "image": "data:image/jpeg;base64,…", "label": "horizontal flip" }
    ]
  }
}
```

**`GET /admin/model/preprocessing-options`**

```jsonc
{
  "dataset_available": true,
  "dataset_label": "dataset-clean",
  "splits": [
    { "id": "train", "classes": [{ "name": "cobra", "count": 195 }, …] },
    { "id": "valid", "classes": [{ "name": "cobra", "count": 24 }, …] }
  ]
}
```

Frontend fetches once for controls, then one sample request per selection change.

### 3.4 Backend implementation notes

- New service `app/services/dataset_samples.py`:
  - resolve `DATASET_PATH` from config (already exists), bundle `class_names` and `image_size` from `MODEL_DIR`,
  - validate `split ∈ {train,valid,test}`, `class ∈ class_names`, `0 ≤ index < count`,
  - build the path from validated components only, then `resolve()` and verify the result stays under the dataset root (reject traversal/symlinks outside),
  - decode with the same Pillow operations as `decode_upload` (JPEG/PNG allow-list, ≤ 20 MP guard), so the visualization cannot claim a pipeline that differs from serving,
  - downscale previews to 224 px JPEG (quality ≈ 80) before base64 so one response stays ~100–200 KB.
- Reuse error style: `AdminServiceError("dataset_unavailable", …, 404)` and `AdminServiceError("invalid_sample", …, 400)`; when the dataset folder is absent the UI shows a configuration hint instead of a crash.
- Extend exported metadata (forward-compatible, optional):
  - `ml/train.py` / `ml/export.py` write `augmentation` parameters and `dataset_path` (relative basename) into `metadata.json`.
  - The endpoint falls back to the documented augmentation defaults and `DATASET_PATH` when older bundles lack these fields; no re-export is required to ship the page.
- Do **not** add PyYAML; do not parse `config.yaml` at request time; do not expose absolute filesystem paths in responses.

### 3.5 Frontend data layer

- `admin-types.ts`: `PreprocessingOptions`, `PreprocessingSample`, `PreprocessingStage`, `PixelStats`, `AugmentationPreview`.
- `admin-client.ts`: `getPreprocessingOptions(token, signal)`, `getPreprocessingSample(token, { split, className, index }, signal)` with strict parsers (same `AdminError('invalid_response', …)` convention).
- `admin-queries.ts`: `adminKeys.preprocessingOptions()` and `adminKeys.preprocessingSample(selection)`; hooks `usePreprocessingOptionsQuery()` and `usePreprocessingSampleQuery(selection)`, enabled only when authenticated and options are loaded.

---

## 4. UI Upgrade Plan

### 4.1 Section navigation

Add a shared, sticky tab bar rendered by the Model insights pages (also useful inside the admin shell):

`Overview · Preprocessing · Evaluation`

- New route `/admin/model/preprocessing` (admin-guarded).
- Sidebar gains a third link under **Model insights**.
- Existing `/admin/model` and `/admin/model/evaluation` keep their URLs; add the tab bar to both.

### 4.2 Overview (`/admin/model`) upgrades

1. **Hero strip**: model name + run id + created date, badges for reload parity, data reviewed, selection split.
2. **KPI row** (from `evaluation` when present): accuracy, macro F1, coverage, accepted accuracy, threshold — large values with small captions.
3. **Pipeline overview**: five compact stage cards (Source → EXIF/RGB → Resize → Tensor → Embedded rescale) with arrows, plus "Preview with a real dataset image" CTA to the new page.
4. **Dataset composition**: replace the flat counts table with a stacked horizontal bar per class (train vs validation), totals and class-weight chips; keep the exact numbers table below for precision.
5. **Quality flags**: highlight classes with recall < 0.80 or rejected > 0, linking to Evaluation.
6. **Input contract**: group chips (size, color, dtype, range, resize, rescale) instead of loose cards.
7. Empty/loading/error states upgraded to skeleton panels with a retry action.

### 4.3 Preprocessing page (`/admin/model/preprocessing`)

Layout top to bottom:

1. **Controls bar** — split select, class select, sample pager (`‹ 3 / 24 ›`), Random, dataset label. All labelled, keyboard accessible, selection announced via polite live region.
2. **Comparison viewer** — tabs `Side by side` / `Slider`:
   - Side-by-side: original (left) vs model input (right), with dimensions and file-size captions.
   - Slider: draggable divider revealing original vs 224 px input (pointer + keyboard arrows), `aria-valuenow` on the handle.
3. **Stage rail** — vertical/horizontal stepper, one card per stage with thumbnail, stage name, formula, and dimension/range chips; active stage expands to show pixel stats (min / max / mean / std).
4. **Tensor readout** — chips for shape `224 × 224 × 3`, dtype, range `[0, 255]`, and embedded rescaling `[-1, 1]`; note "rescaling happens inside the model".
5. **Augmentation preview** — three seeded tiles with a clear "training only · approximate" badge and the parameter chips (20° / 10% / flip).
6. **Empty state** — when `dataset_available` is false: explain that the dataset is not present for this deployment, show the configured label, and note that serving is unaffected.

Visual language: reuse existing tokens (`bg-surface`, `border-border`, `text-forest`, `bg-primary/…`), rounded-2xl cards, `tabular-nums` for metrics. No chart or animation library; CSS transitions only, wrapped in `motion-safe:` and with `motion-reduce` fallbacks.

### 4.4 Evaluation page polish (in scope, light)

- Add the shared tab bar.
- Replace plain metric tiles with the same KPI component and add a compact per-class recall bar inside the table (numeric value retained).
- Keep the confusion matrix accessible; add row totals and a legend explaining intensity.

### 4.5 i18n & accessibility

- All new strings added to `en.ts` and `my.ts`; Burmese catalogue test enforces key parity and placeholder parity.
- `alt` text per stage image, `<figcaption>` captions, labelled selects, focus-visible rings, minimum 44 px targets.
- Data never conveyed by color alone (numbers always present next to heatmap cells).

---

## 5. Implementation Phases

### Phase 1 — Backend sample + options endpoints
1. Add `app/services/dataset_samples.py` (validation, path safety, decode, previews, stats).
2. Register routes in `app/routes/admin.py` (`/admin/model/preprocessing-options`, `/admin/model/preprocessing-sample`).
3. Optional metadata export: augmentation parameters + dataset label in `ml/train.py` / `ml/export.py`; keep old-bundle fallback.
4. Tests: `tests/test_model_preprocessing.py`
   - 401 without admin bearer,
   - options list matches split folders and bundle class names,
   - sample returns 5 stages + 3 augmentation previews with valid base64 prefixes,
   - index out of range → 400, unknown class → 400, missing dataset dir → 404 `dataset_unavailable`,
   - path-traversal attempt rejected,
   - no-store header present.

### Phase 2 — Frontend data layer
5. Types + parsers + client methods + query keys/hooks.
6. Unit test for `parsePreprocessingSample` (valid payload, malformed payload) alongside existing admin-client tests.

### Phase 3 — UI
7. Shared `ModelInsightsTabs` component; route + sidebar link; `safeAdminRedirectPath` update.
8. Overview upgrades (hero, KPI, pipeline cards, composition bars, quality flags).
9. Preprocessing page (controls, comparison viewer, stage rail, tensor readout, augmentation grid, empty state).
10. Evaluation page tab bar + recall bars.
11. `en.ts` / `my.ts` additions.

### Phase 4 — Verification
- `cd serpant-be && .venv/bin/python -m pytest -q` and `ruff check` on touched files.
- `cd serpant-fe && npx tsc --noEmit && npx vitest run && npm run build`.
- Manual admin pass: sign in, open Model insights, switch tabs, change split/class/sample, drag slider, resize to 360 px width, toggle Burmese, confirm images and numbers update and errors render when the dataset path is invalid.
- Confirm one sample response size stays under ~250 KB.

---

## 6. Acceptance Criteria

1. An admin can open **Model insights → Preprocessing**, pick a split/class/sample, and see the real dataset image rendered through source → EXIF/RGB → resize → tensor → embedded rescaling, plus three augmentation previews.
2. Displayed dimensions/range/dtype match `preprocessing.json` and `decode_upload`; the rescaling label reflects the bundle (`x / 127.5 - 1`).
3. Endpoints are admin-only, no-store, path-safe, and return structured errors the UI renders (no raw tracebacks).
4. Dataset absence degrades to an explanatory empty state; prediction and other admin pages are unaffected.
5. Overview has KPI strip, pipeline overview, composition bars and quality flags; all three Model insights pages share tab navigation.
6. TypeScript, frontend tests, backend tests and production build pass; new strings exist in both languages.
7. No new frontend/runtime dependencies; no changes to public `/predict` or unauthenticated API surface.

---

## 7. Risks & Decisions

| Risk | Decision / Mitigation |
|---|---|
| `<img>` cannot send bearer token | Stage images travel as base64 data URIs in the admin JSON response; previews are capped at 224 px to keep payload small. |
| Preview differs from Keras augmentation | Label previews as approximate/training-only; parameters come from exported metadata when available, otherwise documented defaults. |
| Bundle metadata lacks augmentation/dataset fields today | Backward-compatible endpoint fallbacks; exporting the fields is optional and additive. |
| `DATASET_PATH` may point at the wrong/absent dataset | Validate folder existence per split/class; return `dataset_unavailable` and show the configured label in the UI. Absolute paths are never returned. |
| Path traversal via `class` / `split` / filename | Whitelist class names from the bundle, fixed split list, integer index; resolve and confirm containment under the dataset root. |
| Large images / decompression bombs | Reuse `MAX_DECODED_PIXELS`, allow-list JPEG/PNG, bounded read; downscale before encoding. |
| UI scope creep | No chart library, no new UI framework, no public-page redesign; CSS-only visuals with existing tokens. |
| Admin session TTL 30 min | Sample fetches go through the existing query auth-failure handler, which clears the session and returns to admin login. |

---

## 8. Non-Goals

- No upload-your-own-image preprocessing playground (could be a follow-up using the existing upload validator).
- No retraining, model changes, or threshold changes.
- No exposure of dataset images outside the authenticated admin endpoints.
- No new frontend dependencies and no charting library.
- No changes to public prediction, history, auth, or user management.
