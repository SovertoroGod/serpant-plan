# Implementation plan: snake photo identification (frontend + backend)

Status: implementation plan for the local stage. It refines
`serpant-fe/plan/PREDICTION_MODULE_PLAN.md` (which remains the policy/requirements
spec) into the concrete work executed in this stage: a `POST /predict` endpoint
that runs the exported MobileNetV2 artifact in `serpant-be/models/mobilenetv2-clean/`
and a public `/identify` page in the React app.

## Goal

One local end-to-end feature: choose a JPEG/PNG photo in the browser, send it to
Flask, run the existing MobileNetV2 bundle, and show an honest result — accepted
named category, accepted `unknown`, or low-confidence rejection — with a persistent
safety notice and a link to the field guide.

## Artifact facts this plan relies on

`serpant-be/models/mobilenetv2-clean/` contains `model.keras`, `metadata.json`,
`class_names.json`, `preprocessing.json`, `config.yaml`, `reload_parity.json`.

- Ordered labels (never sorted at runtime):
  `banded_krait`, `burmese_python`, `cobra`, `oriental_rat_snake`,
  `reticulated_python`, `russell_viper`, `unknown`.
- Selection threshold from validation: `0.4586234390735627`.
- Preprocessing: frame 0, EXIF transpose, RGB, Pillow bilinear resize to
  `224x224`, float32 in `[0, 255]`; `x / 127.5 - 1` is embedded in the model, so
  serving must not rescale or normalize again.
- `metadata.json` records `model_sha256`, which the loader checks before inference.
- TensorFlow 2.20 / Keras 3.15 are already installed in `serpant-be/.venv`.

## Backend

### Configuration (`app/config.py`)

- Add `MODEL_DIR`, default `models/mobilenetv2-clean`, resolved with the existing
  `backend_path` helper.
- Serving reads labels, preprocessing, threshold, and model ID from that one
  directory; `CONFIDENCE_THRESHOLD` is not consulted by the prediction route.
- `validate_config` requires `MODEL_DIR` to be a non-empty string. A missing or
  broken bundle must not stop the app from serving health/auth; prediction
  answers `503 model_unavailable` instead.

### Files

- `app/services/images.py` — `decode_upload(raw_bytes)`:
  - 7 MiB file ceiling, 20 MP decoded-pixel ceiling, Pillow decompression-bomb
    guard, frame 0, EXIF transpose, RGB, bilinear resize to the bundle's size,
    float32 `[0, 255]`, batched to `(1, 224, 224, 3)`.
  - Actual decoded format must be JPEG or PNG (extension/MIME are ignored).
  - Raises `ImageUploadError(code, message, status)` with stable codes.
- `app/services/classifier.py`:
  - `validate_bundle(directory)` — JSON shapes, label order, class/index map,
    metadata/`class_names.json` agreement, threshold range, image size,
    checksum; no TensorFlow import, so it is unit-testable.
  - `interpret_scores(scores, labels, threshold)` — validated `(7,)` scores,
    argmax with NumPy first-index tie behaviour, `accepted`/`rejected`,
    `unknown` accepted stays `predicted_class = "unknown"`.
  - `ClassifierService(model_dir)` — lazy, once-per-process load under a lock,
    caches load failure, bounded concurrency (one inference; extra work gets
    `503 prediction_busy`), `model(x, training=False)`.
- `app/routes/predict.py` — `POST /predict`:
  - Only the `image` file field, exactly once; no extra form fields; reject
    empty filenames; explicit `Content-Length` ceiling before parsing.
  - Decode via `images.decode_upload`, infer via the service, respond
    `no-store`.
  - Errors use the existing flat shape `{"error": <code>, "message": <text>}`.
- `app/utils/errors.py` — framework `413` becomes `upload_too_large` JSON so
  proxy/framework rejections keep the documented contract.
- `app/__init__.py` — construct the service per app and expose it on
  `app.extensions["snake_classifier"]`.

### Contract

```http
POST /predict
Content-Type: multipart/form-data
image: one JPEG or PNG file
```

```json
{
  "model_id": "mobilenetv2-clean",
  "status": "accepted",
  "predicted_class": "banded_krait",
  "confidence": 0.91,
  "threshold": 0.4586234390735627
}
```

- `accepted` + label; `accepted` + `unknown`; `rejected` + `predicted_class: null`.
- `confidence` is the max softmax score at full precision, compared with `>=`
  against the exported threshold.
- Errors: `400 invalid_upload`/`invalid_image`, `413 upload_too_large`/
  `image_too_large`, `415 unsupported_image_type`, `503 model_unavailable`/
  `prediction_busy`, `500 prediction_failed`. No paths, tracebacks, or image
  contents in responses or logs.

## Frontend

### Files

```
src/features/prediction/
  model/prediction-types.ts      types, runtime response validation, errors
  api/prediction-client.ts       multipart POST /predict with timeout/abort
  components/image-upload.tsx    label, picker, drag & drop, preview, remove
  components/prediction-result.tsx  accepted / unknown / rejected panels
  pages/identify-page.tsx        page composition and query mutation
```

- `POST` uses `FormData` with field `image`; the browser sets the boundary.
  `credentials: 'omit'`, `cache: 'no-store'`, `referrerPolicy: 'no-referrer'`,
  60 s deadline, no automatic retries, abort on replace/remove/reset/unmount.
- Client errors carry stable codes for UI messages (invalid file, too large,
  unsupported type, model unavailable/busy, timeout, network, malformed body).
- Selection is component state only: preview object URL is revoked on
  replace/remove/unmount; upload never fires on selection alone.
- Result panels label the score as "Model score", never accuracy; rejected and
  unknown never present a named species. Every state keeps the safety notice and
  a link to `/#species`.
- Route `/identify` on the shared app shell plus "Identify a snake" links from
  the home header/hero and the general header. Update the homepage FAQ answer
  that currently says prediction is not connected.

## Verification

- Backend: new `tests/test_predict.py` covering upload validation, accepted /
  rejected / accepted-unknown / tie handling, threshold equality, busy and
  unavailable states, bundle validation, and decoding (JPEG/PNG, grayscale,
  alpha, EXIF rotation, corrupt bytes, wrong format, limits). Full suite plus
  `ruff` on touched files.
- Frontend: unit tests for multipart construction, response validation, error
  mapping, timeout/abort, and no retry. `tsc --noEmit`, vitest, `npm run build`.
- Live check: both servers running, a real image through `/identify` compared
  with the raw model output for the same pixels. No image is retained.

## Out of scope

Training/tuning, held-out evaluation, batch or URL prediction, camera capture,
prediction history, Grad-CAM, admin model uploads, deployment, and any change to
the model artifacts.
