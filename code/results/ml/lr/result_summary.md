# Result summary

**Q1. Which model performed best without abstention?**  `tfidf_logreg/classical` — accuracy=0.8476, macro-F1=0.8430.

**Q2. Did abstention improve accuracy on auto-routed tickets?**

- `tfidf_logreg/classical`: calibration-selected policy = threshold@0.60, acc_on_auto Δ = +0.1015, coverage Δ = +0.2954

**Q3. How much coverage was lost?**  See Q2 'coverage Δ' values above.

**Q4. How did calibration-selected policies perform on test?**

- `tfidf_logreg/classical` with `threshold@0.60` (selected on calibration): E[test cost/ticket]=0.4747, reduction vs always-route=+37.71%, vs always-defer=+52.53%.

**Q5. Did classical ML beat small LLMs?**  Only one family was run; comparison skipped.

**Q6. Top error classes:** HR Support→Hardware (n=190), Miscellaneous→Hardware (n=155), Access→Hardware (n=130).

**Q7. Were LLM parse errors significant?**  max parse-error rate across results = 0.0000, invalid-label rate = 0.0000.

**Q8. Camera-ready claim rule:** use only the calibration-selected rows in Q4 and the separately audited claim manifest; do not choose a headline from test rows.

**Q9. Weakest / cautious wording:** any ECE row with high ECE indicates poorly calibrated confidences; cost numbers are illustrative only; if any predictor's parse-error rate is non-negligible, defer-on-parse-failure may inflate apparent abstention safety.
