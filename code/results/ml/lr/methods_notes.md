# Methods notes

## Dataset

- Name: `it_service_ticket_classification`
- Source: `data\it_service_tickets.csv`
- N examples: 47837
- N classes: 8

## Splits

- Train fraction: 0.7
- Calibration fraction: 0.1
- Test fraction: 0.2
- Stratified by label; few-shot examples drawn ONLY from train split.

## Models

- Classical baseline: TF-IDF + Logistic Regression (max_features=100000, ngram_max=2, C=1.0).
- LLM experiments: 0 configured.

## Prompt

- Prompt template version: `v1`
- Output must be JSON with fields `label` (one of allowed labels) and `confidence` (0..1).
- Out-of-set labels are tagged INVALID_LABEL; malformed JSON is tagged PARSE_ERROR.

## Confidence methods
- model_reported

## Abstention policies

- AlwaysRoute (baseline), ThresholdAbstention at thresholds [0.5, 0.6, 0.7, 0.8, 0.9], and AgreementAbstention only when `include_agreement_policies` is explicitly enabled.

## Cost model

- correct_auto_route=0.0, human_triage=1.0, wrong_auto_route_options=[2.0, 5.0, 10.0], default_wrong_auto_route=5.0.

## Evaluation protocol

- Stratified 70/10/20 train/calibration/test split (configurable).
- Isotonic recalibration is fit on the calibration split and applied to the disjoint test split. Candidate threshold rows are evaluated on test only after the operating point is chosen on calibration; selection provenance is saved in result metadata. The standalone `scripts/select_threshold_on_calibration.py` demonstrates the same split-safe protocol.
- Bootstrap CIs: enabled (1000 samples, seed 1337).
