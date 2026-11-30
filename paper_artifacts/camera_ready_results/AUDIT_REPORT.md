# Camera-Ready Numerical Audit Report

Generated exclusively from `claim_manifest.json`. Do not hand-copy values from
older tables or exploratory scripts.

## Results that survive the audit

- TF-IDF + logistic regression: threshold 0.60
  selected on calibration; test cost 0.7630 to
  0.4725; relative reduction
  38.08%
  (ratio-bootstrap 95% CI
  [35.67%,
  40.36%]).
- Its wrong-route rate changes from 15.26%
  to 3.54% while routing
  6742/9567 tickets.
- DistilBERT's post-hoc dense-grid sensitivity selects
  0.94 on calibration and produces a
  34.73%
  test reduction, supporting rather than replacing the predeclared-grid result.
- In the post-hoc 16-setting cost-parameter sensitivity analysis, calibration
  selects a threshold policy in
  15/16 settings. The
  frozen policy beats both trivial policies on held-out test data in
  14/16 settings;
  every positive ratio-bootstrap interval excludes zero. One equal-cost
  boundary selects always-route, and one calibration-selected threshold is
  0.2% costlier than the lower-cost trivial test comparator.

## Reviewer concerns confirmed by the audit

- GPT-4o-mini few-shot isotonic confidence has
  correctness AUROC 0.500 with
  1 unique score. Its low ECE therefore does not
  show useful correctness ranking.
- The LLM-only M=8 agreement control is reported separately from the mixed M=9
  pool; the latter includes the supervised TF-IDF + LR prediction.
- LLM deployment policy results use the analytic break-even threshold 0.80, not
  a threshold chosen on test. Haiku few-shot routes only
  19/1000 tickets and is explicitly a
  low-coverage observation.
- Top-two margin and normalized inverse entropy are now evaluated as non-trivial
  rejection comparators with their thresholds selected on calibration.

## Interpretation rule

The audited manifest controls the camera-ready text. Any claim that conflicts
with it must be corrected or removed. The primary cost conclusion is limited to
this dataset and the illustrative (0,1,5) cost model; the 16-setting analysis is
post-hoc sensitivity evidence, not an organization-specific cost calibration.
