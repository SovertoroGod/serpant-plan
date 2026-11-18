# MobileNetV2 Finalization, Final Evaluation, and Website Integration

Status: planning only. No implementation, evaluation, training, or deployment performed by creating this file.

## 1. Goal and scope

Use the existing `mobilenetv2-clean` model in the React website through the Flask backend, with a frozen confidence policy and an honest held-out evaluation report.

This plan covers the three requested stages in order. Complete and verify each stage before moving to the next. It supersedes the custom-CNN comparison prerequisite for this website-focused workflow; older comparison plans remain historical references. Skipping that comparison does not establish that MobileNetV2 is superior to other architectures.

Out of scope: custom CNN, MobileNetV3, automatic retraining, dataset rebuilding or relabeling, unrelated authentication/CRUD features, visualization endpoints, commits, pushes, and public deployment. The user runs all shell commands, tests, servers, and evaluations. Implementation requires a separate request; this file is not execution approval.

## 2. Verified starting point

- [x] Cleanup build complete: 1,698 retained images; originals preserved.
- [x] Frozen splits: 1,358 training / 170 validation / 170 test.
- [x] Audit gate accepted with documented exception for eight cross-split heuristic candidates. This is not proof of zero leakage.
- [x] Existing model: `serpant-be/models/mobilenetv2-clean/model.keras`.
- [x] Export bundle includes ordered class labels, metadata, preprocessing, config, and reload-parity evidence.
- [x] Validation report exists: accuracy 88.82%, macro F1 approximately 0.889 on 170 samples.
- [x] Validation-selected threshold exists: `0.4586234390735627`.
- [x] Export reload parity recorded on two synthetic inputs; not an API integration test.
- [ ] Formal website-model selection and confidence-policy freeze.
- [ ] Final test evaluation: no `final_test.json` found during planning.
- [ ] Prediction API: `serpant-be/app/routes/predict.py` currently only declares its blueprint.
- [ ] Website upload/prediction flow: current React application is a health-check scaffold.

Evidence:

- `plan/AUDIT_GATE_CLOSURE_PLAN.md`
- `serpant-be/results/cleanup-build-20261112/verification.json`
- `serpant-be/results/cleanup-build-20261112/clean_manifest.json`
- `results/audit-reverify-20261117143349/audit-7i45ffea/audit.json`
- `serpant-be/results/mobilenetv2-clean/validation.json`
- `serpant-be/results/mobilenetv2-clean/threshold.json`
- `serpant-be/models/mobilenetv2-clean/metadata.json`
- `serpant-be/models/mobilenetv2-clean/preprocessing.json`

Clean fingerprint: `6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89`.

## 3. Stage A — Finalize the existing model and confidence policy

### Checklist

- [ ] Confirm that MobileNetV2 is the selected website candidate and that the custom-CNN comparison is intentionally omitted, not claimed complete.
- [ ] Review existing validation metrics: raw accuracy, macro F1, each class's precision/recall/support, confusion matrix, accepted accuracy, rejected count, and coverage.
- [ ] Review weak classes and decide whether the observed validation performance is acceptable for an informational prototype. Set any release criteria before reading final-test results; do not invent an accuracy guarantee.
- [ ] Verify model SHA-256 against exported metadata, class order against the output dimension, and input shape against preprocessing metadata.
- [ ] Verify current dataset contents and split assignment against the frozen fingerprint/manifest, and compare training/validation manifests with the baseline run. Stop on differences.
- [ ] Confirm the exported threshold equals the validation-selected policy. Use exported `metadata.json` as the serving policy source; do not silently replace it with the backend's default threshold or the original training-config value.
- [ ] Retain the existing threshold unless validation-only evidence justifies a different policy. Any policy change must be finalized and consistently versioned before test evaluation; preserve the original export.
- [ ] Record a selection/freeze record containing run ID, model checksum, bundle location, ordered labels, preprocessing contract, exact threshold, validation rationale, dataset fingerprint, frozen test manifest identity, and acceptance date.
- [ ] Record residual leakage uncertainty, unverified species labels and `unknown` coverage, and the limitation that confidence is not a calibrated probability of correctness.
- [ ] Confirm no previous real final-test evaluation/report exists, including alternate output locations or known interrupted attempts.

### Confidence behavior to freeze

- Confidence is the maximum model softmax score.
- Accept when `confidence >= threshold`, matching `ml/evaluate.py`; reject when below it.
- An accepted prediction of the trained `unknown` class is distinct from rejection for low confidence.
- Rejection means insufficient model confidence, not proof that an image contains an unfamiliar species or no snake.
- UI wording must not equate acceptance with safe handling, verified species identity, or absence of venom.

### Exit criteria

A written model/policy freeze exists and the selected immutable bundle is consistent. No new model training or custom-CNN comparison is required to complete this stage. If validation is unacceptable, stop before accessing test and decide further development separately.

## 4. Stage B — Evaluate the frozen model on test once

### Preconditions and checklist

- [ ] Stage A complete; model and threshold frozen before test metrics are seen.
- [ ] Verify the exported config resolves to the accepted `dataset-clean`, ordered labels match, and the metadata results directory is the intended location.
- [ ] Confirm 170 frozen test examples and no existing final-test report. Verify input manifests/checksums without using test predictions for tuning.
- [ ] Run software regression tests before the real evaluation; these are not the final held-out assessment.
- [ ] User runs the final evaluation command exactly once, without threshold selection or a different output path to bypass an existing report.
- [ ] Preserve the report and link it to the frozen model checksum/policy and test manifest.
- [ ] Record raw accuracy, macro F1, per-class metrics/support, confusion matrix, coverage, rejected count, and accepted accuracy. Distinguish raw classification from selective prediction metrics.
- [ ] Review against the predeclared release criteria and document limitations without changing the model or threshold in response to test results.

Commands for the user, only after Stage A is complete:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be
source .venv/bin/activate
make test
make lint
```

Only after tests pass and the final-test preconditions are checked:

```bash
.venv/bin/python -m ml.evaluate \
  --model-dir models/mobilenetv2-clean \
  --split test \
  --final-test
```

Expected report, subject to confirming the exported metadata results directory:
`serpant-be/results/mobilenetv2-clean/final_test.json`.

`ml/evaluate.py` refuses an existing destination, but this is not a global once-only lock: changing output paths could bypass it. Do not do so. If execution fails or is interrupted after predictions may have been produced, inspect what ran and preserve partial evidence before deciding on recovery; do not blindly retry.

### Exit criteria

One final report is saved for the frozen model/policy. Results are reported honestly, even if worse than validation. If results fail release criteria, do not publish the model as ready or retune against that test set; further development needs a separately agreed evaluation strategy and a new independent holdout for an unbiased final claim.

## 5. Stage C — Connect Flask prediction to the React website

### 5.1 Backend artifact loading

Primary existing files: `serpant-be/app/routes/predict.py`, `serpant-be/app/config.py`, and `serpant-be/app/__init__.py`.

- [ ] Add a small classifier service under `app/services/` if no suitable implementation exists; keep route handling separate from model loading and inference.
- [ ] Load the complete trusted local export bundle, not only `model.keras`. Never accept model files or artifact paths from upload clients.
- [ ] Load with Keras `compile=False`, verify checksum, input/output shapes, class order, preprocessing metadata, and frozen threshold.
- [ ] Cache one model instance per application worker instead of reloading for each request; synchronize first load if lazy loading is used.
- [ ] Use `training=False` for inference. Do not construct a fresh ImageNet model or download weights at request time.
- [ ] Keep unrelated health routes usable when prediction is unavailable; expose a controlled 503 from prediction and log diagnostic details server-side without secrets.
- [ ] Make the artifact location configurable using the existing configuration pattern. Avoid independent environment overrides silently changing the frozen policy.

### 5.2 Exact preprocessing contract

Source: exported `preprocessing.json` and existing `ml/pipeline.py` image loader. Reuse the exact loader behavior or extract a shared implementation if needed; verify parity rather than approximate it independently.

- [ ] Decode the first image frame, apply EXIF orientation, and convert to RGB.
- [ ] Resize to 224 × 224 using Pillow bilinear interpolation.
- [ ] Produce float32 RGB pixels in `[0, 255]`, with batch shape `(1, 224, 224, 3)`.
- [ ] Do not divide by 255 or apply MobileNet preprocessing again. The exported model already contains `x / 127.5 - 1` rescaling.
- [ ] Ensure training augmentation is inactive and repeated inference on the same decoded image is stable.
- [ ] Verify inference preprocessing against the evaluation loader on non-test fixtures, including EXIF, grayscale, and transparency cases.

### 5.3 Proposed API contract

This is a new contract to implement, not an existing endpoint:

- `POST /predict`
- Request: `multipart/form-data` with exactly one image field named `image`.
- Success JSON: `model_id`, `status`, `predicted_class`, `confidence`, and `threshold`.
- `status`: `accepted` or `rejected`.
- `predicted_class`: ordered-label argmax when accepted; `null` when rejected. An accepted `unknown` remains the string `unknown`.
- `confidence` and `threshold`: numbers from 0 to 1, not rounded before comparison.
- Error JSON: a consistent `error` object with a stable code and safe message.
- Status codes: 400 missing/invalid image; 413 request too large; 415 unsupported format; 503 model unavailable; 500 unexpected inference failure without traceback disclosure.

Upload safeguards:

- [ ] Initially allow JPEG/PNG and verify actual decoded content rather than trusting extension or MIME alone.
- [ ] Enforce the configured request-size limit and an explicit decoded-pixel limit to prevent decompression-bomb resource exhaustion.
- [ ] Reject empty, malformed, unsupported, and oversized uploads with JSON errors, including framework-level 413 responses.
- [ ] Process uploads in memory without persisting user images or using client filenames as filesystem paths.
- [ ] Configure CORS for the actual frontend origin; preserve backend port 5000 and report conflicts rather than silently switching ports.

### 5.4 React upload and result flow

Primary existing files: `serpant-fe/src/api.ts`, `serpant-fe/src/App.tsx`, and existing styles/tests.

- [ ] Add a typed API client using the existing API-base configuration; send `FormData` without manually setting its multipart Content-Type header.
- [ ] Add image selection, local preview, upload action, loading state, and a clear reset/retry flow.
- [ ] Block duplicate submissions and prevent a stale response from replacing results after the selected image changes.
- [ ] Handle accepted target class, accepted `unknown`, rejected low confidence, invalid file, oversized file, network failure, and unavailable model distinctly.
- [ ] Show model confidence as a score, not a guarantee of correctness. Display readable class names without changing model class ordering.
- [ ] If showing evaluation results, label validation versus final-test metrics and sample sizes accurately; use only an explicitly allowlisted report source, not arbitrary server file access.
- [ ] Include a persistent safety notice: informational prediction only; do not approach or handle a snake based on this result; seek qualified local help.
- [ ] Use accessible file-input labels, keyboard-operable controls, announced loading/errors, and responsive mobile layout.
- [ ] Revoke preview object URLs and cancel or ignore obsolete requests when appropriate.

### 5.5 Verification

- [ ] Backend unit tests with a stub classifier for response shape, status codes, threshold equality, accepted `unknown`, rejection, and model-unavailable behavior.
- [ ] Artifact/service tests for label-shape mismatch, missing/inconsistent metadata, checksum mismatch, and model caching.
- [ ] Image validation tests for corruption, misleading filenames, empty input, unsupported formats, request-size and pixel limits.
- [ ] Preprocessing parity tests and a real exported-model API smoke test using approved non-test fixtures. No repeat held-out evaluation for integration debugging.
- [ ] Frontend tests for multipart requests, response handling, loading, retry, reset, and stale-response prevention.
- [ ] User runs backend tests/lint and frontend tests/build; exact commands below.
- [ ] User starts backend and frontend. Verify the actual flow in a browser, including mobile layout, keyboard use, accepted/rejected/unknown outcomes through controlled fixtures, errors, console/network output, and the existing health check.
- [ ] Record whether browser testing actually occurred; automated test/build success alone does not establish end-to-end feature correctness.

Commands after implementation, in separate terminals:

Backend checks and local development server:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be
source .venv/bin/activate
make test
make lint
flask --app app:create_app run --port 5000
```

Frontend checks and local development server:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-fe
npm test
npm run build
npm run dev
```

Before starting servers, provide the exact non-secret artifact and API-origin configuration required by the implemented code. Do not print or overwrite secrets. These are local development servers, not public deployment commands.

## 6. Final completion and public-use boundary

- [ ] Model/policy freeze record complete.
- [ ] One final held-out report saved and release criteria reviewed.
- [ ] Backend uses the exact frozen artifact, label order, preprocessing, and threshold.
- [ ] React upload-to-prediction flow verified end to end.
- [ ] Software checks and browser evidence recorded.
- [ ] Limitations, model score semantics, and safety warning visible and documented.
- [ ] Hosting feasibility assessed before any public release: TensorFlow/runtime availability, model memory, cold start, worker count, latency, and request concurrency.
- [ ] Public operation requires a separately approved deployment/security stage: production server, HTTPS, trusted origins, request/rate/concurrency controls, privacy/log retention, and failure monitoring. Local success does not establish PythonAnywhere free-tier compatibility.

Deliverable for this plan: a finalized MobileNetV2 bundle with result data and a verified local website prediction flow. No public deployment is performed automatically.
