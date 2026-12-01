# Threats to validity

**Internal.** Label noise in public ticket datasets, prompt-template sensitivity, and non-determinism of remote LLM endpoints (mitigated by temperature=0 in defaults).

**External.** Generalization to private enterprise corpora is not established; the cost model is illustrative.

**Construct.** Accuracy on auto-routed tickets assumes a fixed mapping from category to downstream queue; misroute consequences may vary across organizations.

**Conclusion.** Point estimates without bootstrap CIs are reported by default; enable `bootstrap.enabled: true` in config for paired CIs on the headline abstention comparison.
