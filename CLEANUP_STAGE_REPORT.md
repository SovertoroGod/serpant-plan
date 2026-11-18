# Dataset Cleanup Stage Report

Status: **build complete; audit gate accepted with documented exception**.
Date: 2026-11-12.
Scope: dataset review, source-family grouping, clean-copy build. No training, no test evaluation, no deployment.

## 1. Result summary

| Item | Value |
| --- | --- |
| Source images audited | 2,291 |
| Retained images (one per source group) | 1,698 |
| Omitted images (non-representative family members) | 593 |
| Train / valid / test groups | 1,358 / 170 / 170 |
| Target proportions | 80 / 10 / 10 |
| Source fingerprint | `d6fb23cd5387548d1ad8929b6008fbbf37f9cff274468bfe7ab5d5c82990ef9a` |
| Clean fingerprint | `6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89` |
| Source unchanged during build | yes |
| Copies independently verified | yes |
| Build status | `complete` |

Retained counts per split and class:

| Class | Train | Valid | Test |
| --- | ---: | ---: | ---: |
| banded_krait | 196 | 24 | 24 |
| burmese_python | 182 | 23 | 23 |
| cobra | 195 | 24 | 24 |
| oriental_rat_snake | 222 | 28 | 28 |
| reticulated_python | 168 | 21 | 21 |
| russell_viper | 166 | 21 | 21 |
| unknown | 229 | 29 | 29 |

Every class has at least three independent groups, so group-stratified splitting succeeded.

## 2. Review and policy decisions

The prepared review contained 679 heuristic near-duplicate edges from the source audit, all initially `uncertain`.

| Decision source | Edges or families | Result |
| --- | --- | --- |
| Cross-split visual review, part 1 | 10 components | all `same_source` |
| Cross-split visual review, part 2 | 30 components | all `same_source` |
| Provenance visual review, same-source families | 27 families | confirmed cross-split links |
| Provenance visual review, mixed families | 3 families | split into confirmed subgroups; no merge across subgroups |
| Exact duplicate groups | 28 groups | grouped automatically by file and normalized-pixel hash |

Merge result:

- 128 audit edges resolved by the 40 component decisions (85 cross-split, 43 within-split).
- 10 existing audit edges confirmed by provenance review.
- 46 new reviewed edges added through `additional_edges`.
- 541 remaining within-split edges grouped under the approved conservative policy.
- 0 unresolved `uncertain` edges.

Approved policy note recorded in the review:

> User-approved 2026-11-12: unreviewed within-split pHash candidates are grouped only for leakage safety; this is not a visual source-identity claim.

The within-split grouping is a conservative deduplication choice. It prevents near-duplicates from being separated across the new splits. It is not a claim that every grouped pair was visually verified as one photograph.

## 3. Artifacts

Source audit:

- `serpant-be/results/audit-o1t15zx3/audit.json`
- `serpant-be/results/audit-o1t15zx3/review.json`
- contact sheets `matches-*.png`, `sample-*.png`

Review inputs:

- `serpant-be/results/cleanup-review-o4eqiyh4/review.json` (prepared template)
- `serpant-be/results/cleanup-review-o4eqiyh4/candidate_groups.json`
- `serpant-be/results/cleanup-review-o4eqiyh4/cross_split_review_part1.json`
- `serpant-be/results/cleanup-review-o4eqiyh4/cross_split_review_part2.json`
- `serpant-be/results/cleanup-review-o4eqiyh4/provenance_review.json`
- `serpant-be/results/cleanup-review-o4eqiyh4/review-final.json`
- `serpant-be/results/cleanup-review-o4eqiyh4/merge-report-final.json`

Build output:

- `dataset-clean/` at the workspace root
- `serpant-be/results/cleanup-build-20261112/verification.json`
- `serpant-be/results/cleanup-build-20261112/source_manifest.json`
- `serpant-be/results/cleanup-build-20261112/review_decisions.json`
- `serpant-be/results/cleanup-build-20261112/source_groups.json`
- `serpant-be/results/cleanup-build-20261112/clean_manifest.json`
- `serpant-be/results/cleanup-build-20261112/split_summary.json`

`clean_manifest.json` records, for every source image, its group, canonical status, assigned split, destination path, destination hash, and the review edges that affected it.

## Staged completion confirmation (2026-11-17)

- Re-audited `dataset-clean`: 1,698 images (train 1,358 / valid 170 / test 170), zero exact file and pixel duplicate groups, 8 cross-split heuristic candidates at hamming distance 6, all `cross_label: false`.
- Reviewed pairs recorded as `different_source / not confirmed leakage`.
- Decision recorded in `plan/AUDIT_GATE_CLOSURE_PLAN.md`.
- Plan records updated: `plan/CLEANUP_STAGE_REPORT.md` (section 6) and `plan/TRAINING_PHASE_PLAN.md`.

## 4. Reproduction commands

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be

.venv/bin/python scripts/merge_cleanup_reviews.py \
  --review results/cleanup-review-o4eqiyh4/review.json \
  --candidate-groups results/cleanup-review-o4eqiyh4/candidate_groups.json \
  --component-review \
    results/cleanup-review-o4eqiyh4/cross_split_review_part1.json \
    results/cleanup-review-o4eqiyh4/cross_split_review_part2.json \
  --provenance-review results/cleanup-review-o4eqiyh4/provenance_review.json \
  --output results/cleanup-review-o4eqiyh4/review-final.json \
  --report results/cleanup-review-o4eqiyh4/merge-report-final.json \
  --group-unreviewed-within-split \
  --policy-note "User-approved 2026-11-12: unreviewed within-split pHash candidates are grouped only for leakage safety; this is not a visual source-identity claim."

.venv/bin/python -m ml.cleanup build \
  --audit results/audit-o1t15zx3/audit.json \
  --review results/cleanup-review-o4eqiyh4/review-final.json \
  --destination /Users/renn/Desktop/you-know-who/serpantsnap-v2/dataset-clean \
  --results-dir results/cleanup-build-20261112 \
  --policy-reviewed
```

Both outputs are exclusive: rerunning requires new destination and results paths.

## 5. Remaining limitations

- Clean re-audit and re-verification are complete. Eight cross-split heuristic candidates remain and are accepted with a documented exception; absence of leakage is not certified.
- Species labels are unchanged and were not verified by a knowledgeable reviewer.
- The `unknown` class still contains mixed non-target imagery; its coverage is not certified.
- Undetected source relationships may remain because review covers only known exact and heuristic candidates.
- The within-split grouping policy may omit a small number of genuinely distinct images.
- Training readiness, model performance, and hosting feasibility are not established by this stage.

## 6. Re-audit result (dataset-clean)

Re-audit command:

```bash
cd /Users/renn/Desktop/you-know-who/serpantsnap-v2/serpant-be

.venv/bin/python -m ml.audit \
  --dataset /Users/renn/Desktop/you-know-who/serpantsnap-v2/dataset-clean \
  --results-dir results
```

Initial audit artifact: `serpant-be/results/audit-uhmnmqig/audit.json` (workspace-relative).
Saved re-verification: `results/audit-reverify-20261117143349/audit-7i45ffea/audit.json` (workspace-relative); fingerprint and summary counts match.
Clean fingerprint: `6a6bab85e68ffd51b3f40c557d240cabfeb1960636c3a3fcf328e2dc4522bc89` (unchanged from build).

### Acceptance checks

| Check | Result |
| --- | --- |
| Images decoded | 1,698 / 1,698 |
| Exact file cross-split duplicate groups | 0 |
| Exact normalized-pixel cross-split duplicate groups | 0 |
| Exact cross-label duplicate groups | 0 |
| Heuristic cross-split near-duplicate pairs | 8 candidates |
| Classes present | 7 |
| Independent groups per class | >= 3 for all classes |

### Cross-split near-duplicate candidate review

Exact cross-split duplicates are zero. The audit still reported 8 heuristic cross-split near-duplicate candidates at perceptual Hamming distance 6, all flagged for human review. Those were reviewed against `results/audit-uhmnmqig/matches-000.png` and `matches-001.png`.

Reviewed pairs and decision:

1. `test/banded_krait/6143809b...` vs `train/banded_krait/6d016ff5...` — same species, same 220x220 framing, distinct file and pixel hashes. Visually similar banded krait close-ups, not the same cropped frame. Decision: **different_source / not confirmed leakage**.
2. `test/burmese_python/f1f5b27f...` vs `valid/burmese_python/8e88289e...` — same species, both 220x220, distinct hashes. Visually similar ball python, not same exact crop. Decision: **different_source / not confirmed leakage**.
3. `test/cobra/0325b8bd...` vs `train/cobra/5133cc2b...` — same species, both 220x220, distinct hashes. Similar cobra posture/hood, not identical frame. Decision: **different_source / not confirmed leakage**.
4. `test/oriental_rat_snake/8e601f2f...` vs `train/oriental_rat_snake/aa74072d...` — same species, both 220x220, distinct hashes. Similar rat snake on similar ground. Decision: **different_source / not confirmed leakage**.
5. `train/burmese_python/51b7b0fa...` vs same `valid/burmese_python/8e88289e...` as #2 — second train image similar to the same validation image. Distinct hashes. Decision: **different_source / not confirmed leakage**.
6. `train/cobra/61a9824d...` vs `valid/cobra/b516118c...` — same species, both 220x220, distinct hashes. Similar cobra with spectacle mark. Decision: **different_source / not confirmed leakage**.
7. `train/oriental_rat_snake/82ea4205...` vs `valid/oriental_rat_snake/550888c0...` — same species, both 220x220, distinct hashes. Similar rat snake head/body. Decision: **different_source / not confirmed leakage**.
8. `train/reticulated_python/ebbfe682...` vs `valid/reticulated_python/3ea8b497...` — same species, both 220x220, distinct hashes. Similar python coils. Decision: **different_source / not confirmed leakage**.

No pair was an exact file or exact normalized-pixel duplicate, and none was visually confirmed as the same cropped source frame. All 8 are pHash proximity candidates, which is why the audit reports them separately from exact duplicates. They do not, on this review, establish cross-split leakage.

Note: this is still a heuristic pass. Flat-patterned snakes can collide, and crops can be missed. The audit’s own limitations still apply.

### Independent groups per class

Independent groups here means source-family groups after exact-duplicate grouping and reviewed/unreviewed near-duplicate grouping, not raw image counts. From `results/audit-uhmnmqig/audit.json`, the conservative grouping — exact duplicate groups plus all heuristic near-duplicate edges merged — yields:

| Class | Independent groups (conservative) |
| --- | --- |
| banded_krait | 240 |
| burmese_python | 225 |
| cobra | 236 |
| oriental_rat_snake | 275 |
| reticulated_python | 205 |
| russell_viper | 208 |
| unknown | 286 |

No mixed-label components were created by these edges. Every class is far above the 3-independent-group minimum used by the split assignment step in `ml/cleanup.py`.

This is consistent with the cleanup build’s prior certification that every class had at least three independent groups. The clean re-audit does not contradict that.

### Phase 1 status

- Phase 1 exact-duplicate requirements: **pass**.
- Phase 1 heuristic cross-split requirement as written in `plan/TRAINING_PHASE_PLAN.md`: **met with the documented exception** — 8 candidates remain, all reviewed as `different_source / not confirmed leakage`; no pair is confirmed same-source, and none is an exact or confirmed-equivalent duplicate.
- Independent groups per class: **pass**.
- Dataset fingerprint: stable.

Interpretation: the clean build’s leakage safety is intact at the exact-duplicate level. The 8 cross-split heuristic candidates are perceptual-hash proximity items, all reviewed as non-confirmed leakage; no explicit decision to treat the clean dataset as zero-leakage is recorded. The gate is resolved by the explicit user acceptance above, not by relaxing any threshold.

### What this means for training

The 8 reviewed cross-split heuristic candidates are recorded as `different_source / not confirmed leakage`. The audit gate is **accepted** on the explicit basis documented in `plan/AUDIT_GATE_CLOSURE_PLAN.md`: the reviewed evidence does not confirm leakage, but the zero-candidate standard was not met and the residual perceptual-hash proximity is accepted with a documented exception. No changes to dataset, config, training, or deployment artifacts were made in this stage. Any later change to the dataset or split identity reopens the gate.

## 7. Handoff to training

Cleanup and audit-gate closure are complete. The existing `mobilenetv2-clean` baseline is trained and exported, with validation accuracy 88.82% and macro F1 0.889; these are not final test results. It remains eligible for baseline comparison under the accepted limitations. The next stage is a custom CNN on the same cleaned splits, followed by validation-only selection, one final test evaluation, and final handoff. See `plan/TRAINING_PHASE_PLAN.md` for current status and commands.
