# Serpent Snap v2 — Dataset Cleanup and Real Training Plan

## 1. Objective and status

Resolve source-image leakage across dataset splits, preserve the original images, and establish defensible validation and test sets before training real models.

Status reconciled on 2026-11-17: source review, conservative grouping, clean-copy build, and re-audit are complete; the audit gate is accepted with a documented exception for 8 cross-split heuristic candidates. The clean training config and trained/exported MobileNetV2 baseline exist. Custom CNN training, validation comparison and final selection, final test evaluation, and handoff remain pending.

Evidence: `plan/CLEANUP_STAGE_REPORT.md`, `plan/AUDIT_GATE_CLOSURE_PLAN.md`, and the saved artifacts referenced in `plan/TRAINING_PHASE_PLAN.md`. The starting-point section below is historical, not current status. This document does not authorize automatic deletion, relabeling, deployment, or command execution.

## 2. Starting point

The previous implementation and verification established:

- Independent `serpant-be/` and `serpant-fe/` repositories; the workspace root is not a Git repository.
- A local dataset with seven classes and 2,291 images: 1,832 train, 229 validation, and 230 test.
- Working audit, data pipeline, model builders, training, evaluation, and export modules under `serpant-be/ml/`.
- MobileNetV2 as the configured baseline, with a custom CNN option.
- 165 passing backend/ML tests and passing Ruff checks at the previous verification.
- Synthetic training and reload verification, but no real-data model or real evaluation scores.
- CPU-only TensorFlow device detection in the local environment.

Existing audit evidence:

- `serpant-be/results/audit-o1t15zx3/audit.json`
- `serpant-be/results/audit-o1t15zx3/review.json`
- Contact sheets alongside those reports.

Audit findings:

| Finding | Count |
| --- | ---: |
| Images decoded successfully | 2,291 |
| Exact duplicate groups | 28 |
| Exact groups crossing splits | 1 |
| Heuristic near-duplicate pairs | 679 |
| Heuristic pairs crossing splits | 85 |
| Detected cross-label duplicate conflicts | 0 |

Byte-hash and normalized-pixel duplicate categories overlap; do not add their counts. Candidate pairs are not unique source-image groups and must not be interpreted as counts of independent images.

Visual review already confirmed that some train/test pairs reuse the same source image through rotation, mirroring, or resizing. No detected cross-label duplicates does not prove that species labels are correct.

## 3. Scope and safeguards

### Included

- Refreshing evidence if the source dataset has changed.
- Reviewing duplicate candidates and source-image relationships.
- Recording review decisions and unresolved label concerns.
- Building a separate cleaned dataset with reproducible, group-aware splits.
- Verifying original-file preservation and clean-copy integrity.
- Re-auditing corrected splits.
- Training and comparing models using validation data only.
- Final held-out evaluation after model and threshold selection are frozen.

### Excluded

- Deleting, moving, overwriting, or relabeling original images in `dataset/`.
- Automatically treating every perceptual match as a confirmed duplicate.
- Frontend changes, prediction API implementation, authentication, or CRUD features.
- Remote repository creation, commits, pushes, or deployment.
- Promising PythonAnywhere inference feasibility or a target accuracy.

### Non-negotiable rules

1. Preserve the original dataset byte-for-byte.
2. Keep every confirmed source-image family in exactly one split.
3. Do not tune models, augmentation, or thresholds using test performance.
4. Do not claim that a clean automated audit proves all leakage is absent.
5. Do not claim species labels are verified without knowledgeable review.
6. Do not use `--data-reviewed` merely to bypass an unresolved data-quality blocker.

## 4. Phase A — Verify the source snapshot

### Actions

1. Confirm the current dataset path, split directories, class names, and image counts.
2. Compare a freshly calculated dataset fingerprint with the existing audit fingerprint.
3. If files changed, rerun the audit and base all subsequent decisions on the new report.
4. Record each supported source image's relative path, byte size, SHA-256, class, and original split.
5. Record the audit parameters, dependency versions, and review date.

### Deliverables

- A source manifest tied to a specific dataset fingerprint.
- A current audit report and contact sheets.

### Acceptance

Every later review decision and output image can be traced to this source snapshot. A fingerprint mismatch stops reuse of stale review decisions until affected files are reviewed again.

## 5. Phase B — Review duplicate candidates and labels

### Review order

1. Exact duplicates crossing splits.
2. Heuristic near-duplicate candidates crossing splits.
3. Within-split exact and near-duplicate candidates.
4. Filename/provenance hints suggesting related source images that the perceptual audit missed.
5. Questionable class labels and the coverage of the `unknown` class.

Review within-split candidates too: removing train/test leakage alone does not prevent duplicated examples from disproportionately weighting a class or source.

### Decision categories

Assign each reviewed relationship one of:

- `same_source`: the images are copies or transformations of the same original.
- `different_source`: the similarity is coincidental or depicts distinct source photographs.
- `uncertain`: the available evidence is insufficient.

Record the image paths, reviewer, rationale, and evidence reference. Do not infer source identity from a short basename such as `1.jpg` alone.

### Source-family grouping

- Group exact duplicates automatically by verified hashes.
- Merge confirmed `same_source` relationships into source families.
- Inspect transitive groups: a single incorrect relationship can merge unrelated families.
- When provenance is available, also consider photos from the same capture sequence or observation as a grouping constraint.
- Resolve uncertain cross-split relationships before declaring readiness. If resolution is impossible, propose conservative co-location or exclusion from the cleaned copy, record the tradeoff, and obtain agreement.

### Label review

- Have a knowledgeable reviewer assess questionable snake species labels.
- Never silently relabel source images based on visual guesses.
- Record any approved corrected label in the clean-copy manifest while preserving the original label and file.
- Check whether `unknown` represents only miscellaneous non-snake objects or also includes out-of-scope snakes.
- Document that a learned `unknown` class and a confidence threshold do not guarantee detection of unfamiliar or dangerous species.

### Deliverables

- Machine-readable review decisions.
- Source-family mapping.
- An unresolved-issues list, including any label or provenance concerns.

### Acceptance

Cross-split source relationships are resolved or conservatively handled under an agreed policy. Remaining label limitations are explicit, not presented as completed verification.

## 6. Phase C — Agree on the clean-copy policy

### Recommended policy

- Create a separate `dataset-clean/` in the workspace root.
- Never reuse or overwrite an existing directory of that name; inspect it first and select a new versioned destination if necessary.
- Use independent file copies, not hard links to original files.
- Collapse exact duplicate content to one canonical representative in the cleaned copy.
- Prefer original, unaugmented source photographs when reliably identifiable; generate training augmentation dynamically through the existing pipeline.
- If the original cannot be identified, retain a deterministic representative or keep reviewed variants together under an explicitly documented policy.
- Prefer one representative per source family in validation and test so repeated variants do not inflate evaluation sample size.
- Preserve every omitted source path in a manifest with its reason and retained representative; omission from the clean copy is not deletion from the original dataset.

### Decisions to record before copying

- Handling of uncertain matches and disputed labels.
- Representative-selection rules.
- Whether any reviewed variants remain in training.
- Target split proportions and acceptable deviations.
- The fixed split seed.

### Tradeoff

Deduplication may substantially reduce the number of usable independent examples. A smaller honest dataset is preferable to inflated evaluation scores, but the resulting per-class support must be reported before training.

## 7. Phase D — Build reproducible group-aware splits

### Allocation strategy

1. Construct the retained source-family list after applying the agreed copy policy.
2. Stratify by class while assigning whole groups, never individual variants.
3. Start with approximately 80% train, 10% validation, and 10% test, matching the original intent.
4. Balance independent source-family counts as well as image counts; do not force exact image ratios by breaking groups.
5. Use deterministic ordering and a saved seed.
6. Ensure each class has independent examples in all splits. If there are too few groups, stop and propose additional data or an explicitly revised evaluation strategy.
7. Save the assignment before model training and do not alter it in response to model performance.

### Proposed layout

```text
serpantsnap-v2/
├── dataset/                       original, unchanged
├── dataset-clean/                 new, reviewed dataset
│   ├── train/<class>/
│   ├── valid/<class>/
│   └── test/<class>/
└── serpant-be/
    └── results/<cleanup-id>/
        ├── source_manifest.json
        ├── review_decisions.json
        ├── source_groups.json
        ├── clean_manifest.json
        ├── split_summary.json
        └── verification.json
```

These cleanup deliverables now exist under `serpant-be/results/cleanup-build-20261112/`; `verification.json` records completion, unchanged source files, and verified copies.

### Clean manifest fields

For each retained or omitted source image, record:

- Original relative path, class, and split.
- Source SHA-256 and source-family identifier.
- Review decision and any approved label correction.
- Retained/omitted status and reason.
- Canonical representative, if applicable.
- Destination relative path and assigned split for retained files.
- Destination SHA-256 after copying.

Use collision-safe destination names so similarly named images from different original splits cannot overwrite one another.

### Acceptance

All output images have traceable provenance, every source family belongs to one split, every intended class is represented, and repeated allocation with the same inputs and seed produces the same manifest.

## 8. Phase E — Verify and re-audit

### Required checks

- Compare original source hashes before and after copying: no changed, missing, or added original files.
- Compare copied-file hashes against their source hashes.
- Verify no destination path collisions or partial copies.
- Validate image decoding, class consistency, and nonempty splits.
- Verify no source-family identifier crosses splits.
- Run the existing exact/pixel/perceptual audit on the cleaned copy.
- Require zero cross-split exact duplicates.
- Review remaining heuristic cross-split candidates and require zero unresolved confirmed source leaks.
- Compare per-class image counts and independent-group counts before and after cleanup.

A heuristic false positive may remain in the report if its review decision is documented. A zero-candidate report alone does not establish that all crops, capture sequences, or mislabeled examples have been detected.

### Tests for cleanup tooling

- Originals remain unchanged.
- Copies preserve bytes and use collision-safe names.
- Exact duplicates and confirmed transformed variants remain in one split.
- Uncertain cases cannot silently pass as reviewed.
- Stale fingerprints invalidate affected decisions.
- Allocation is deterministic and preserves class coverage when feasible.
- Too few independent groups fail clearly.
- Existing destinations are not overwritten.
- Source changes during processing are detected before declaring success.

### Training-readiness gate

Proceed only after the copy policy, split summary, audit findings, and remaining label limitations are reviewed. Freeze the cleaned manifest and its fingerprint.

## 9. Phase F — Connect the cleaned dataset to training

### Configuration

- Completed: use dedicated `serpant-be/ml/config-clean.yaml`, pointing at `../../dataset-clean`. Preserve the default `ml/config.yaml` original-dataset path. Derive the custom CNN config from the clean config, not the default.
- Keep backend API configuration unchanged because prediction integration is outside this phase.
- Preserve the existing config-relative path behavior.
- Rerun backend/ML tests and lint after any tooling or configuration changes.
- Record the cleaned manifest fingerprint with real training experiments.

### Existing commands

From the workspace root:

```bash
make -C serpant-be setup-ml
make -C serpant-be test
make -C serpant-be lint
```

Clean auditing is already complete. Any later re-audit must explicitly target the clean dataset, rather than rely on the default original-dataset config:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be
.venv/bin/python -m ml.audit --dataset /Users/renn/Desktop/you-know-who/serpantsnap-v2/dataset-clean --results-dir results
```

Run module commands from `serpant-be/` using `.venv/bin/python` as shown in `plan/TRAINING_PHASE_PLAN.md`. The cleanup CLI is implemented and the completed build is recorded in `plan/CLEANUP_STAGE_REPORT.md`.

## 10. Phase G — Train the MobileNetV2 baseline

### Before a full run

- Confirm disk space and available compute.
- Confirm that pretrained ImageNet weights can be retrieved or are already cached.
- Do not silently replace pretrained initialization with random weights if retrieval fails.
- Use a short train/validation-only timing run to estimate CPU cost; label it as a diagnostic, not a final result.
- Record any adjustments to batch size, epochs, or image size in a saved configuration.

### Training stages

1. Train the classification head with the backbone frozen.
2. Fine-tune selected backbone layers at a lower learning rate, keeping BatchNorm statistics frozen.
3. Use class weights derived from training data only.
4. Apply dynamic augmentation only during training.
5. Select the best checkpoint using validation loss.
6. Save histories, labels, preprocessing metadata, run configuration, and source-manifest reference.

The baseline is already trained and exported. The following is an optional future fine-tuning example, not an outstanding requirement or a command to rerun the completed baseline. Any new experiment needs a fresh run ID and validation-only selection. From `serpant-be/`:

```bash
.venv/bin/python -m ml.train \
  --config ml/config-clean.yaml \
  --data-reviewed \
  --fine-tune-epochs 10 \
  --fine-tune-layers 20 \
  --fine-tune-lr 0.00001 \
  --select-threshold
```

These fine-tuning values are starting points, not established optimal settings. Full real-data training may take significant time on the currently detected CPU-only environment.

## 11. Phase H — Train the custom CNN comparison

- Use the same cleaned split manifest and fixed class ordering.
- Use a separately saved configuration with `model: custom`.
- Omit MobileNetV2 fine-tuning arguments.
- Preserve a unique run identifier and all experiment settings.
- Compare models using validation metrics only.
- Do not claim that one seed or one small validation split establishes universal superiority.

### Comparison criteria

- Validation macro F1.
- Per-class recall, precision, F1, and support.
- Confusion patterns and particularly weak classes.
- Validation loss and signs of overfitting.
- Rejection coverage and accepted-prediction accuracy.
- Model size and measured local inference latency.

Model selection should consider class-specific failures, not only overall accuracy. If a class performs poorly, document the limitation and investigate using training/validation evidence without opening the test set for tuning.

## 12. Phase I — Freeze policy and evaluate once

### Freeze before test access

Record:

- Selected model/run identifier and model checksum.
- Ordered class mapping and preprocessing contract.
- Selected confidence threshold and validation-based selection rationale.
- Clean test manifest fingerprint.
- Final evaluation configuration.

The current threshold utility is `(accepted correct - accepted incorrect) / all samples`, with rejection worth zero and ties favoring greater coverage. This is a generic selective-classification objective, not a venomous-snake safety guarantee.

### Final evaluation

From `serpant-be/`, replace `<run-id>` with the selected run:

```bash
.venv/bin/python -m ml.evaluate \
  --model-dir models/<run-id> \
  --split test \
  --final-test
```

- Do not supply threshold-selection options for the test split.
- Report per-class metrics and confusion matrices alongside sample/group counts.
- Distinguish raw argmax classification metrics from metrics after confidence rejection.
- Do not repeatedly evaluate candidate models on test data to choose a winner.
- If test results motivate further development, report that the test set is no longer untouched; obtain a new independent holdout for a future unbiased final assessment.

## 13. Phase J — Verify artifacts and hand off

### Expected outputs

- Reviewed clean dataset and immutable provenance manifests.
- MobileNetV2 and custom-CNN run configurations and histories.
- Validation comparison with selected-model rationale.
- One final held-out test report for the selected model.
- Exported `.keras` model with ordered labels, preprocessing metadata, threshold policy, checksum, and reload-parity evidence.

### Final checks

- Reload the selected exported model and verify consistent predictions.
- Confirm inference does not need access to training directories to determine class order.
- Record remaining label, dataset-coverage, confidence, and generalization limitations.
- Confirm no original images or frontend files were changed.
- Keep deployment feasibility separate: local training success does not establish PythonAnywhere free-tier inference compatibility.

## 14. Stop conditions

Pause and report instead of continuing when:

- The source dataset no longer matches the reviewed fingerprint.
- Candidate source groups or class labels conflict without a defensible resolution.
- A class lacks enough independent groups for meaningful validation/test coverage.
- An existing clean destination would be overwritten.
- Copy/hash verification fails.
- Confirmed source leakage remains across cleaned splits.
- Pretrained weights cannot be obtained for the proposed transfer-learning baseline.
- Resource limits make the proposed training run impractical.
- Training produces non-finite values or invalid artifacts.

Do not bypass these conditions by deleting evidence, weakening tests, silently changing model initialization, or describing diagnostic results as final results.

## 15. Completion checklist

- [x] Source snapshot verified and fingerprinted.
- [x] Source families recorded: 40 cross-split components reviewed, provenance links merged, and 541 remaining within-split edges conservatively grouped under the approved policy; final merge has zero uncertain edges.
- [x] Label and unknown-class limitations documented; this is not knowledgeable taxonomic verification.
- [ ] Knowledgeable species-label review and unknown-class coverage certification (remaining limitation, not completed by audit acceptance).
- [x] Clean-copy and conservative grouping policies agreed upon.
- [x] Separate cleaned dataset generated reproducibly: 1,698 retained, 593 omitted.
- [x] Original-file hashes unchanged; copied files verified.
- [x] Group-aware splits frozen and re-audited: 1,358 / 170 / 170.
- [x] Audit gate accepted with documented exception for 8 heuristic cross-split candidates; no confirmed same-source leakage recorded, but independence is not certified.
- [x] Cleanup/backend/ML tests and lint recorded passing: 204 total tests; 14 evaluation tests separately recorded. Not rerun during this documentation update.
- [x] MobileNetV2 baseline trained locally and exported; validation accuracy 88.82%, macro F1 0.889, synthetic reload parity passed.
- [ ] Custom CNN comparison trained on the same splits.
- [ ] Model and confidence policy selected using validation only.
- [ ] Final test evaluated once after selection.
- [ ] Selected artifacts reload successfully and reports include limitations.

## Immediate next action

Prepare and train the custom CNN on the same accepted cleaned dataset and frozen splits as the existing MobileNetV2 baseline. Follow Phase 4 in `plan/TRAINING_PHASE_PLAN.md`; derive the custom config from `ml/config-clean.yaml`, not `ml/config.yaml`.

Do not rebuild the cleaned dataset or rerun the completed baseline merely to progress. Preserve existing artifacts. After the custom run, compare using validation only; final model/threshold selection, one final test evaluation, and handoff remain separate pending stages. The user runs all commands.
