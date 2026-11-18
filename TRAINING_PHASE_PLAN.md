# Training Phase Plan

Status: cleanup build and re-audit complete; audit gate accepted with documented exception; clean config prepared; MobileNetV2 baseline trained and exported. Next: custom CNN comparison.

Status reconciled against saved artifacts on 2026-11-17. Commands are for the user to run; this documentation update does not execute them.
Entry point: one existing clean dataset used — `/Users/renn/Desktop/you-know-who/serpantsnap-v2/dataset-clean/` (1,698 images).
Goal: verify the clean dataset, then train and freeze a MobileNetV2 baseline and a custom CNN comparison without touching test data until selection is complete.

## 1. Rules

- `dataset/` is the immutable source; never edit it.
- `dataset-clean/` is the training input; never regenerate it in place.
- The test split is used exactly once, after model and threshold selection.
- All selection uses validation only.
- No relabeling and no manual image edits.
- Species labels and `unknown` coverage are still unverified; any training run must record that limitation.
- Do not commit, push, or deploy during this phase.

## 2. Phase 1 — Re-audit the clean dataset

Command:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be

.venv/bin/python -m ml.audit \
  --dataset /Users/renn/Desktop/you-know-who/serpantsnap-v2/dataset-clean \
  --results-dir results
```

Initial clean re-audit: `serpant-be/results/audit-uhmnmqig/audit.json` (workspace-relative).
Saved re-verification: `results/audit-reverify-20261117143349/audit-7i45ffea/audit.json` (workspace-relative); counts and fingerprint match.
Clean fingerprint: `6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89`.

Acceptance criteria in the re-audit:

| Check | Required | Status |
| --- | --- | --- |
| Images decoded | 1,698 | pass |
| Exact cross-split duplicate groups | 0 | pass |
| Normalized-pixel cross-split duplicate groups | 0 | pass |
| Cross-label duplicate groups | 0 | pass |
| Heuristic cross-split pairs | 0 | not met verbatim; 8 reviewed candidates remain |
| Classes present | 7 | pass |
| Independent groups per class | at least 3 | pass |

Stop condition: if any cross-split candidate appears, stop and inspect the contact sheet before training.

Cross-split candidate review: the 8 remaining heuristic pairs were reviewed against the match contact sheets and confirmed as non-exact, perceptual-hash proximity candidates, not confirmed source-frame leakage. They are recorded in `plan/CLEANUP_STAGE_REPORT.md` as a limitation, not as confirmed leakage.

Note: the audit gate was accepted on the explicit basis in `plan/AUDIT_GATE_CLOSURE_PLAN.md` — the reviewed evidence does not confirm leakage, but the zero-candidate standard was not met and the residual perceptual-hash proximity is accepted with a documented exception.

Staged completion (2026-11-17): audit re-run on `dataset-clean` returned 1,698 images (train 1,358 / valid 170 / test 170), zero exact file and pixel duplicate groups, 8 cross-split heuristic candidates at hamming distance 6 (all `cross_label: false`); all 8 recorded as `different_source / not confirmed leakage`; decision recorded in `plan/AUDIT_GATE_CLOSURE_PLAN.md`; `plan/CLEANUP_STAGE_REPORT.md` (section 6) and `plan/TRAINING_PHASE_PLAN.md` updated.

Independent groups per class were verified from the re-audit under conservative grouping; every class remains well above the 3-group minimum.

Record the clean audit path and fingerprint in `plan/CLEANUP_STAGE_REPORT.md`.

## 3. Phase 2 — Point training at the clean dataset

After the re-audit passes, do not overwrite the default config's original-dataset path. Instead, use a dedicated clean-dataset training config so the original `../../dataset` stays reachable through the audit artifacts.

Created for this phase: `serpant-be/ml/config-clean.yaml` with:

```yaml
dataset_path: ../../dataset-clean
```

The default `serpant-be/ml/config.yaml` still points at `../../dataset`.

Then confirm the synthetic suite still passes:

```bash
make test
make lint
```

These tests use temporary synthetic images only; they do not read the real dataset.

Phase 2 result in this workspace: `make test` 204 passed; `make lint` passed.

## 4. Phase 3 — Train the MobileNetV2 baseline

Completed. Historical command below is retained for reference; do not rerun or overwrite the existing `mobilenetv2-clean` run:

```bash
.venv/bin/python -m ml.train \
  --config ml/config-clean.yaml \
  --data-reviewed \
  --select-threshold \
  --run-id mobilenetv2-clean
```

`ml/config-clean.yaml` selects `model: mobilenetv2` and `dataset_path: ../../dataset-clean`.

Decision gate: `--data-reviewed` acknowledges the audit and review work, not taxonomic label verification. Confirm that limitation is acceptable before running. The clean re-audit passed with the documented exception: 8 heuristic cross-split candidates remain, all reviewed as `different_source / not confirmed leakage`; the audit gate is accepted, not certified as zero leakage.

Verified existing outputs:

- `runs/mobilenetv2-clean/` — config snapshot, labels, manifests, stage histories, best model.
- `results/mobilenetv2-clean/validation.json` — validation report.
- `results/mobilenetv2-clean/threshold.json` — validation-selected threshold.
- `models/mobilenetv2-clean/` — exported `.keras`, metadata, labels, preprocessing, reload-parity check.

Resource notes:

- TensorFlow currently uses CPU only.
- 1,358 training images at 224x224 for up to 30 epochs can take a long time. Run it in a persistent terminal and keep the machine awake.
- Early stopping uses validation loss with patience 5.
- The saved baseline records ImageNet initialization. Do not silently substitute random initialization in any later transfer-learning run.

Phase 3 complete: `results/mobilenetv2-clean/validation.json` reports 170 validation samples, accuracy 0.888235294117647, macro F1 0.8889899186513797, and validation-selected threshold 0.4586234390735627. `models/mobilenetv2-clean/reload_parity.json` records successful reload parity on two synthetic inputs (maximum absolute error 0.0). These are validation and serialization checks, not final test results.

MobileNetV2 baseline eligibility: remains eligible **only for a baseline comparison**, under the documented audit-gate acceptance and its residual-risk limitation. Any dataset or split change requires reassessment and consistent retraining before comparison. No baseline rerun is required merely to close the documentation stage.

## 5. Phase 4 — Train the custom CNN comparison

Pending; this is the next training stage. After confirming `ml/config-custom.yaml` does not already exist, create it from the clean config, not the default original-dataset config:

```bash
cp -n ml/config-clean.yaml ml/config-custom.yaml
```

Edit `ml/config-custom.yaml` only, setting the model and preserving the cleaned dataset path:

```yaml
model: custom
dataset_path: ../../dataset-clean
```

Before running, verify the dataset fingerprint and split assignments still match the accepted manifests and baseline, and confirm the new run/output directories do not already exist.

Command:

```bash
.venv/bin/python -m ml.train \
  --config ml/config-custom.yaml \
  --data-reviewed \
  --select-threshold \
  --run-id custom-cnn-clean
```

Both runs use the same seed, dataset, splits, and validation-only selection. This keeps the comparison fair.

## 6. Phase 5 — Select using validation only

Compare, for both runs:

- validation macro F1;
- accepted accuracy and coverage at the selected threshold;
- per-class recall, especially `unknown`;
- overfitting gap between training and validation loss.

Selection utility is defined in `ml/evaluate.py`:

```text
maximize (accepted correct - accepted incorrect) / all samples
rejection utility 0; ties choose lowest threshold (maximum coverage)
```

Do not inspect `results/<run>/final_test.json`; it must not exist yet. Do not tune epochs, augmentation, threshold, or class weights against test.

Freeze:

- selected run ID;
- model artifact directory;
- threshold and its validation rationale;
- short written comparison of baseline versus custom CNN.

## 7. Phase 6 — Evaluate the frozen model on test once

Command:

```bash
.venv/bin/python -m ml.evaluate \
  --model-dir models/<selected-run-id> \
  --split test \
  --final-test
```

This writes `results/<selected-run-id>/final_test.json`. The tool refuses to overwrite an existing report, so a second run requires a new decision and a new artifact.

Report results with the limitations:

- clean-dataset scope and 593 omitted source-family members;
- unverified labels and `unknown` composition;
- confidence rejection is low-confidence rejection, not an unknown-species guarantee;
- CPU-only training and any runtime constraints.

## 8. Phase 7 — Artifact and handoff check

- `models/<run-id>/model.keras` reloads and matches predictions (export already checks parity).
- `class_names.json`, `preprocessing.json`, `metadata.json`, and `config.yaml` are present.
- `verification.json` from the cleanup build still reports `status: complete`.
- The final test report exists once and only once.
- Summarize baseline versus custom CNN using validation metrics, not test.

## 9. Stop conditions

Stop and report instead of continuing if:

- the clean re-audit finds cross-split leakage;
- a class has fewer than three independent groups;
- pretrained weights are unavailable and the baseline would need to change;
- any step would read or tune on test before Phase 6;
- an output directory already exists and would be overwritten;
- source or destination paths overlap.

## 10. Next-stage commands

Run from `serpant-be/` only after preparing and checking the custom config as described in Phase 4. Do not rerun the completed cleanup or baseline merely because historical commands remain above.

```bash
make test
make lint
.venv/bin/python -m ml.train --config ml/config-custom.yaml --data-reviewed --select-threshold --run-id custom-cnn-clean
```

Stop after the custom run for validation comparison. The final-test command in Phase 6 is not part of this next-stage command sequence.

## 11. Completion checklist

- [x] Clean dataset re-audited; 8 cross-split heuristic candidates accepted with a documented exception, not a zero-leakage certification.
- [x] Dedicated training config points at `dataset-clean`.
- [x] Backend and ML tests and lint recorded passing: 204 tests and lint; evaluation tests separately recorded as 14 passed. No tests rerun during this documentation update.
- [x] MobileNetV2 baseline trained and exported.
- [x] Baseline validation threshold and two-input synthetic reload-parity report saved.
- [ ] Custom CNN comparison trained and exported.
- [ ] Model and threshold selected using validation only.
- [ ] Test evaluated exactly once.
- [ ] Artifacts reload and reports include limitations.
