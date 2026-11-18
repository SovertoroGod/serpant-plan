# Detailed Explanation of the Audit-Gate Closure Stage

Status: **complete — accepted with a documented exception**, reconciled on 2026-11-17.

## What was completed

The clean dataset was built and re-audited, the remaining cross-split candidates were recorded with review limitations, and explicit residual-risk acceptance was written into `plan/AUDIT_GATE_CLOSURE_PLAN.md`. That decision is no longer pending.

| Check | Saved result |
| --- | --- |
| Images decoded | 1,698 / 1,698; zero decode errors |
| Train / validation / test | 1,358 / 170 / 170 |
| Exact file duplicate groups | 0 |
| Normalized-pixel duplicate groups | 0 |
| Heuristic cross-split candidates | 8, all Hamming distance 6 |
| Heuristic within-split candidates | 15 |
| Cross-label candidates | 0 |
| Classes | 7 |
| Conservative independent groups per class | At least 3 |

## Evidence and frozen dataset

Paths below are relative to the workspace root:

- Build verification: `serpant-be/results/cleanup-build-20261112/verification.json`.
- Frozen image/split assignment: `serpant-be/results/cleanup-build-20261112/clean_manifest.json`.
- Initial clean audit: `serpant-be/results/audit-uhmnmqig/audit.json`.
- Saved re-verification: `results/audit-reverify-20261117143349/audit-7i45ffea/audit.json`.
- Review record: `plan/CLEANUP_STAGE_REPORT.md`, section 6.
- Acceptance decision: `plan/AUDIT_GATE_CLOSURE_PLAN.md`.

The build and both clean audit reports record the same clean fingerprint:

`6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89`

## What acceptance means

The eight pairs are recorded as `different_source / not confirmed leakage`. That recorded review is not proof of independence: distinct file or pixel hashes alone cannot rule out crops, transformations, or related captures. The zero-candidate standard was not met. The gate closed through explicit acceptance of residual risk, not by changing the audit threshold or proving leakage absent.

Species labels and `unknown` coverage remain unverified. The acceptance applies to the recorded dataset and splits; changing either requires reassessment and consistent retraining before model comparison.

## Existing baseline

`serpant-be/models/mobilenetv2-clean/` already contains the exported MobileNetV2 baseline. Its saved validation report records 170 samples, 88.82% accuracy, macro F1 0.889, and threshold 0.4586234390735627 selected using validation. Reload parity passed on two synthetic inputs. The run records `test_used: false`.

The baseline remains eligible for comparison under the accepted limitations; it is not the final selected model. Closing this stage does not require rerunning or overwriting it.

## Verification scope

The saved re-verification audit supports the image counts, fingerprint, and duplicate statistics above. The closure record reports 14 passing evaluation tests; the training plan reports 204 passing backend/ML tests and passing lint. No saved terminal transcript for the 14-test run was located during status reconciliation, and no commands were run for this documentation update. Software tests do not certify dataset independence or taxonomic labels.

No dataset rebuild, config/code change, model training, threshold tuning, final test evaluation, or deployment is performed by this documentation update.

## Next stage and remaining work

1. Prepare a separate custom CNN config from `serpant-be/ml/config-clean.yaml`, preserving `dataset_path: ../../dataset-clean`, the frozen splits, and seed.
2. Train on the training split, using validation only for checkpoint and threshold selection. The user runs commands; do not train on validation or use test results for tuning.
3. Compare the custom CNN with the existing baseline and freeze the model and confidence policy using validation only.
4. Evaluate the selected model on test once, then complete final artifact and handoff checks.

Only the custom CNN stage is next. Later selection and final evaluation are separate stages. Current instructions and checklist are in `plan/TRAINING_PHASE_PLAN.md`.
