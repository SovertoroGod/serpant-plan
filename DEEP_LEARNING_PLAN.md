# Serpent Snap v2 — Deep-Learning Plan

## Objective

Build a reproducible local training and evaluation pipeline, then export verified model artifacts for later backend inference integration.

## Scope and boundaries

- Implement ML code inside `serpant-be/` using the existing configuration and environment.
- Keep the shared dataset at the workspace root in `dataset/`.
- Leave the frontend unchanged.
- Report dataset problems before modifying images or split assignments.
- Train locally; PythonAnywhere inference compatibility and resource limits must be verified separately.
- Prediction API integration and deployment are outside this phase.
- Implementation and synthetic verification are complete; real-data training remains blocked on dataset leakage review.

## Current implementation status

- Implemented `ml/audit.py`, `ml/pipeline.py`, `ml/model.py`, `ml/train.py`, `ml/evaluate.py`, and `ml/export.py` inside `serpant-be/`.
- MobileNetV2 is the configured baseline; custom CNN remains selectable through YAML configuration.
- The full backend/ML suite passes: 165 tests, including synthetic custom-CNN training, offline MobileNetV2 fine-tuning, deterministic reruns, and export/reload parity. Ruff checks pass.
- TensorFlow currently detects only a CPU. Pretrained weight downloads and real-data accuracy have not been tested.
- Keras/NumPy emit dependency deprecation warnings; a synthetic untrained-model reload also emits an optimizer-state warning.
- The dataset contains seven classes and 2,291 images: 1,832 training, 229 validation, and 230 test images. Originals remain unchanged.
- Audit report: `serpant-be/results/audit-o1t15zx3/audit.json`; visual-review notes: `review.json` in the same directory. These generated results are Git-ignored.
- The audit found 28 exact duplicate groups, including one train/validation group, and 679 heuristic near-duplicate pairs, including 85 cross-split pairs. Byte and pixel duplicate counts overlap and must not be added.
- Visual review of `matches-000.png` confirms some train/test pairs reuse source images through rotation, mirroring or resizing. The current splits are not ready for trustworthy evaluation.
- Eight sampled training `unknown` images contain miscellaneous animals, objects and body parts; unseen-snake coverage and species labels still need knowledgeable review.
- No real-data model, real validation score, or final test score has been produced. Synthetic test artifacts are not product models.

## Commands

Run from the workspace root:

```bash
make -C serpant-be setup-ml
make -C serpant-be audit-quality
make -C serpant-be test
make -C serpant-be lint
```

Training requires an explicit acknowledgement of completed dataset review. Do not use it to bypass the unresolved leakage findings. After agreeing on corrected, source-grouped splits and updating the dataset path if needed, run from `serpant-be/`:

```bash
.venv/bin/python -m ml.train --config ml/config.yaml --data-reviewed --fine-tune-epochs 10 --fine-tune-layers 20 --fine-tune-lr 0.00001 --select-threshold
```

The fine-tuning settings above are starting values, not validated optimal choices. For custom CNN comparison, use a config with `model: custom` and omit fine-tuning arguments.

Training exports a unique `models/<run-id>/` bundle and writes only validation reports. Threshold selection maximizes `(accepted correct - accepted incorrect) / all samples`; rejection has zero utility, and ties prefer greater coverage. This objective is not a safety or unknown-species guarantee.

After selecting a model and freezing its policy using validation data only, run final evaluation from `serpant-be/`, replacing `<run-id>` with the selected run:

```bash
.venv/bin/python -m ml.evaluate --model-dir models/<run-id> --split test --final-test
```

Evaluation uses saved labels and threshold metadata. Existing output files are never overwritten. An explicit `--select-threshold` evaluation on validation is report-only and does not update an exported policy.

## Next decision before real training

Review cross-split candidates and agree on a separate cleaned dataset or source-grouped split manifest that preserves original images. Confirmed variants of the same source must stay in one split; rerun the audit and freeze corrected splits before training. No regrouping or deletion has been performed.

## 1. Audit dataset quality

**Start here:** file integrity alone does not establish a trustworthy evaluation dataset.

- Check exact duplicates and flag likely near-duplicates across training, validation, and test splits.
- Check for related or augmented copies that could leak between splits.
- Review class balance and representative labels, especially the `unknown` class.
- Treat near-duplicate detection as a review aid, not automatic proof that files should be removed.
- Report findings and proposed corrections before changing images or splits.
- Reserve test data for final evaluation; never use its performance to tune the model.

**Deliverable:** a dataset-quality report and a clear decision on whether the current splits are suitable for training.

## 2. Build the reproducible data pipeline

- Save a fixed, ordered class mapping for training, evaluation, export, and inference.
- Implement image decoding, resizing, and architecture-specific preprocessing consistently.
- Apply configurable augmentation only to training images.
- Set reproducible seeds and document any remaining platform-dependent nondeterminism.
- Shuffle training data reproducibly and retain incomplete final batches.
- Calculate balanced class weights using training labels only.
- Keep validation and test processing deterministic and unaugmented.

**Deliverable:** a tested data pipeline with stable labels, correct preprocessing, and complete sample coverage.

## 3. Implement model options

### Primary baseline: MobileNetV2

- Use pretrained weights as the starting point for the relatively small training dataset.
- Train the classification head with the pretrained backbone frozen.
- Fine-tune selected backbone layers afterward with a lower learning rate.
- Keep preprocessing identical between training and future inference.

### Comparison baseline: custom CNN

- Implement the custom CNN option supported by the existing configuration.
- Compare it against MobileNetV2 using the same splits and evaluation metrics.
- Select the model based on validation results rather than assuming either architecture is best.

**Deliverable:** configurable model builders with output dimensions matching the saved class mapping.

## 4. Make training reliable

- Add model checkpoints, early stopping, and learning-rate reduction.
- Save the effective configuration, ordered labels, and training history for each run.
- Record enough run metadata to reproduce and compare experiments.
- Add a tiny synthetic training-and-reload smoke test before running full training.
- Verify preprocessing, output shape, complete batches, and saved-model reload behavior through tests.

**Deliverable:** a tested training entry point that saves the best validation checkpoint and associated run metadata.

## 5. Train locally and evaluate

- Run the initial MobileNetV2 baseline locally, then the custom CNN comparison.
- Use validation data for architecture selection, hyperparameter choices, and confidence-threshold tuning.
- Measure per-class precision, recall, F1, support, and the confusion matrix, not just overall accuracy.
- Inspect errors and weak classes without promising a target score before obtaining evidence.
- Distinguish an explicit `unknown` prediction from a prediction rejected for low confidence.
- Do not treat confidence or the `unknown` class as a guarantee that unfamiliar inputs will be recognized correctly.
- Freeze model and threshold choices before evaluating the selected model on the test split once.

**Deliverable:** validation comparisons and a final held-out test report for the selected model.

## 6. Export usable artifacts

- Save the selected model in `.keras` format under `serpant-be/models/`.
- Export ordered class labels and preprocessing metadata alongside the model.
- Record the selected confidence threshold and rejection behavior.
- Store run outputs under `serpant-be/runs/` and evaluation reports under `serpant-be/results/`.
- Verify that reloaded model predictions match the original model within an appropriate numerical tolerance.
- Keep artifact formats suitable for later prediction API integration.

**Deliverable:** a verified model bundle and reports that can be consumed without inspecting the training dataset at inference time.

## Recommended first implementation milestone

Complete **Step 1: dataset-quality audit** and **Step 2: reproducible data pipeline** before model training. Resolve any evaluation-leakage concerns before relying on validation or test metrics.

## Completion criteria

- Dataset-quality findings are reviewed and any required corrections agreed upon.
- Training and evaluation use stable class ordering and consistent preprocessing.
- Training smoke tests and relevant backend/ML regression tests pass.
- Runs preserve configuration, history, and best-checkpoint metadata.
- Model selection and threshold tuning use validation data only.
- Final reports include per-class metrics and a confusion matrix.
- Exported artifacts reload successfully and preserve predictions.
- No frontend changes or production deployment are required to complete this phase.
