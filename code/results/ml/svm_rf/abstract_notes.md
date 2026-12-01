# Abstract notes

1. **Problem statement.** Automated routing of IT support tickets is asymmetric in cost: a wrong automated route wastes engineer time, while human triage is slower but safer.

2. **Method summary.** We study confidence-aware abstention for ticket classification: the classifier is allowed to defer uncertain tickets to a human triage queue.

3. **Dataset / models.** We evaluate classical (TF-IDF + Logistic Regression) and LLM-prompted classifiers on a public IT-ticket classification dataset, using stratified train/calibration/test splits.

4. **Key result.** The best policy attains accuracy=0.8623, macro-F1=0.8632, and includes calibration-selected policies evaluated once on test; use the audited claim manifest for any numerical headline under our default cost model.

5. **Practical implication.** Even imperfect classifiers can be operationalised safely when paired with a simple, calibrated confidence threshold for deferral.
