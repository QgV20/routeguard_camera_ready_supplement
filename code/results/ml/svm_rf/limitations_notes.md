# Limitations

1. The public dataset may not represent all enterprise IT-ticket queues.

2. We do not deploy live; results are offline only.

3. We did not run a human user study of triage cost.

4. LLM results depend on model version and prompt; small wording changes can shift accuracy.

5. LLM-reported confidence may be poorly calibrated — we report ECE for transparency.

6. The cost model is illustrative; real cost parameters must be tuned per organization.

7. Prompted LLMs use zero-shot or few-shot inference; the trained neural baseline is fine-tuned DistilBERT.
