# AUDIT GATE CLOSURE — DECISION RECORD

Stage: cleanup → audit-gate closure — complete, accepted with limitations (2026-11-17). The existing baseline is retained for comparison.
Dataset: `dataset-clean/` (1,698 images; 7 classes; train/valid/test)
Clean fingerprint: `6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89`
Original fingerprint (pre-clean audit source): `d6fb23cd5387548d1ad8929b6008fbbf37f9cff274468bfe7ab5d5c82990ef9a`
Re-audit artifact: `serpant-be/results/audit-uhmnmqig/audit.json`
Review evidence artifact: `serpant-be/results/cleanup-review-o4eqiyh4/`
Final decision status: **ACCEPTED WITH DOCUMENTED EXCEPTION TO THE ZERO-CANDIDATE GATE**

## Decision

The audit gate is **accepted** for the purpose of proceeding toward training/model selection only
under the following documented exception, and not as a zero-leakage claim.

1. The re-audit reported 8 heuristic near-duplicate candidates that are cross-split, with
   perceptual similarity (Hamming distance 6) but distinct hashes (`different_source / not
   confirmed leakage`). No confirmed same-source pair exists among them, and none of the eight was
   confirmed to be an unsafe copy, a shared crop, or a cross-label duplication.
2. The gate's zero-candidate standard was not met. The audit explicitly notes that perceptual
   hashing can collide and that crops and other relatives may be missed, and that a zero-candidate
   count cannot prove all equivalent captures were detected. Lowering the similarity threshold
   merely to make the warnings disappear would not resolve possible leakage, so it was not used.
3. The reviewer examined the 8 cross-split pairs side by side against the review evidence and found
   no shared original for any pair. Each is judged `different_source / not confirmed leakage`. The
   decision to move forward is an **explicit acceptance of the documented residual risk** — not a
   certification that the clean dataset is leakage-free.

## Rationale

- No pair among the 8 is confirmed same-source, and no pair is confirmed identical or a transformation
  of the same original image.
- The observed similarity is confined to the same species and the same 220x220 framing, which is
  consistent with siblings from the same collection session, but the filenames in the review
  evidence images could not be trusted as ground truth, so no pair is recorded as `same_source`.
  The only status that could be asserted is `different_source / not confirmed leakage`.
- The audit's own limitations (perceptual-hash collisions, missed crops/relatives, filename provenance
  not being conclusive) remain unresolved and are recorded below as unresolved limitations.
- No dataset, config, training, or deployment change is produced by this stage.

## Unresolved limitations

- Perceptual-hash heuristics can produce false-positive proximity; a Hamming distance of 6 does not
  prove the two frames are the same original.
- Crops, rotations, mirrors, and resizes can be missed by the heuristic matcher; a zero-candidate
  report does not certify that all such relatives were detected.
- Filename/provenance hints in the review evidence images were transcribed by an external vision
  model and were treated as untrusted; their content could not be independently verified.
- The `unknown` class is not certified; coverage of that class is not part of this decision.
- The within-split grouping policy may omit a small number of genuinely distinct images.

## Dataset fingerprint

`6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89`

Frozen split identity: retained images = one per source group; exact and reviewed near-duplicate
groups assigned to exactly one split, train/valid/test per `clean_manifest.json`; no split changed by
this stage.

## Training eligibility of the existing MobileNetV2 baseline

The existing `mobilenetv2-clean` run/model remains eligible **only for a baseline comparison**.
It was trained with the clean dataset config (`dataset_path: ../../dataset-clean`, `model:
mobilenetv2`), reported `test_used: false`, `selection_split: valid`, 1,358/170/170 train/valid/test,
seed 42 (or the config's record), and threshold taken from the validation split. No test image, no
selection-tune against test, and no leakage mitigation beyond the documented acceptance was applied.
Any later change to the dataset or to the split identity would require reassessment and retraining of
the baseline; this record does not change that eligibility condition.

## Files updated by this stage

- `plan/AUDIT_GATE_CLOSURE_PLAN.md` — decision recorded above.
- `plan/AUDIT_GATE_CLOSURE_DETAILED_EXPLANATION.md` — detailed explanation.
- `plan/CLEANUP_STAGE_REPORT.md` — section 6 updated with the final decisions.
- `plan/TRAINING_PHASE_PLAN.md` — training-phase eligibility statement updated.

## Verification summary

- Re-audited `dataset-clean` (2026-11-17): 1,698 images decoded (1,358 train / 170 valid / 170 test), zero exact file and zero exact normalized-pixel duplicate groups, 8 heuristic cross-split candidates at hamming distance 6 (all `cross_label: false`).
- Confirmed the existing MobileNetV2 baseline artifacts and `ml/config-clean.yaml`.
- Recorded execution result: `pytest serpant-be/ml/tests/test_evaluate.py` — 14 passed. No saved terminal transcript was located during status reconciliation; tests were not rerun for the documentation update.
- Saved re-verification artifact (workspace-relative): `results/audit-reverify-20261117143349/audit-7i45ffea/audit.json`; fingerprint and summary match the earlier clean audit.

## Completion checklist

- [x] Clean build and re-audit evidence recorded.
- [x] Eight candidate reviews and their limitations recorded.
- [x] Explicit residual-risk acceptance recorded; no zero-leakage claim.
- [x] Dataset fingerprint and frozen split identity recorded.
- [x] Existing baseline comparison eligibility recorded.
- [x] Stage handed off to custom CNN training; model selection and final test remain pending.
