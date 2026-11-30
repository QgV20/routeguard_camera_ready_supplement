# RouteGuard ICTAI 2026 camera-ready supplement

This archive is the reproducibility companion to *Cost-Aware Abstention for
LLM-Based IT Ticket Classification*. It is not the IEEE Version of Record.

## What is authoritative

- `paper_artifacts/camera_ready_results/claim_manifest.json` is the numerical
  source of truth.
- `paper_artifacts/camera_ready_results/verification_receipt.json` records an independent
  recomputation of the manifest-controlled primary numerical fields.
- `paper_artifacts/camera_ready_results/lr_cost_model_sensitivity.csv` records
  the 16 calibration-selected cost-parameter settings reported in the paper.
- `CLAIM_ARTIFACT_LEDGER.md` maps paper claims to their source artifacts.
- `MANIFEST.sha256` hashes every payload file in this archive.

The original review-time source and supplementary archives are retained
privately by the author and are not redistributed here. Their SHA-256 values in
`CLAIM_ARTIFACT_LEDGER.md` identify those immutable historical inputs without
publishing an outdated manuscript or obsolete supplementary package.

## Data and external services

The dataset is not redistributed. Download version 1 of the public *IT Service
Ticket Classification Dataset*, place it at `code/data/it_service_tickets.csv`,
and verify SHA-256:

`044fdace33fa564e1e60453f2941dafc95539c99878b0d32746950394b9dd4d4`

That value is the SHA-256 of the downloaded raw CSV file. Historical
`paper_bundle/reproducibility_statement.md` files use `2f4d3b96…ec011` for a
different object: the deterministic hash of the normalized rows after loading
and parsing. Both are provenance checks, but they are not interchangeable.

Frozen LLM per-ticket outputs needed for the reported analysis are included, so
the camera-ready manifest can be verified without issuing new LLM calls. New API
queries are not exact reproductions of the May/July 2026 endpoint states.

## Verification commands

From `code/`, with the dataset at the path above, the strict receipt was
validated with CPython 3.14.3 on x86-64 and the supplied constraint file:

```bash
python3.14 -m venv .venv
.venv/bin/python -m pip install -e '.[test]' \
  -c requirements-camera-ready-lock.txt
.venv/bin/python -m pytest -q
.venv/bin/python scripts/verify_camera_ready_manifest.py \
  --paper-dir ../paper_artifacts
.venv/bin/python scripts/verify_public_claims.py \
  --artifact-dir artifacts/ictai2026
.venv/bin/python scripts/baselines_on_llm_subsample.py
```

`ENVIRONMENT.txt` records the interpreter-visible platform and every installed
package. Re-fitting estimators on another processor architecture can produce
small floating-point differences and, for random forests, a few different
predictions even with the same seed and package versions. Such a run is a
portability check, not an exact receipt reproduction; the hashed frozen
prediction vectors and manifest remain the archival audit record. The ordinary
project supports Python 3.11+, but that broader range is not an exact numerical
lock for this deposit.

Because the two obsolete review-time ZIPs are retained privately rather than
republished, the public verification run reports `PASS_WITH_SKIPS` for those two
historical hash-only inputs. It still recomputes all 100 released-input and
scientific checks, including 16 independently recomputed cost-sensitivity rows.
Creating a release receipt with `--receipt-output` requires
the author's complete private workspace and refuses to proceed if any input is
unavailable.

The last command reproduces Table II from
`artifacts/ictai2026/table_ii_common_subset.json`. That sanitized artifact
contains labels, predictions, confidences, and review-time source hashes, but no
ticket text; it therefore runs directly from this archive.

The packaged classical error-analysis CSV is an aggregate projection containing
only model/setting identifiers, true and predicted labels, and counts. Its
review-time example-ticket column is deliberately excluded. The complete dataset
and per-ticket text arrays are not redistributed; the paper itself quotes only
three brief illustrative excerpts from the public dataset.

To regenerate the numerical source of truth rather than only verify it:

```bash
.venv/bin/python scripts/generate_camera_ready_manifest.py \
  --paper-dir ../paper_artifacts
.venv/bin/python scripts/verify_camera_ready_manifest.py \
  --paper-dir ../paper_artifacts
```

Regeneration updates manifest timestamps. Compare numerical fields rather than
expecting byte-identical JSON after regeneration. The two private review-time
ZIPs are optional provenance anchors: when they are absent, the generator retains
their recorded expected hashes and marks them `not_redistributed`; when present,
it verifies their hashes before continuing.

Two standalone diagnostic commands use only files included in this archive:

```bash
.venv/bin/python scripts/llm_cost_analysis.py
.venv/bin/python scripts/precision_comparison.py
```

The first reproduces the fixed analytic-threshold LLM cost summary from the
sanitized per-ticket inputs. The second compares classification and parse-error
rates across the original and alternate-provider open-model runs. It does not
claim to isolate quantization or independently verify serving precision.

The verification command is read-only by default, so it does not invalidate
`MANIFEST.sha256`. When intentionally refreshing the frozen receipt while
building a new release candidate, add:

```bash
.venv/bin/python scripts/verify_camera_ready_manifest.py \
  --paper-dir ../paper_artifacts \
  --receipt-output ../paper_artifacts/camera_ready_results/verification_receipt.json
```

## Scope

The primary `(0,1,5)` costs are illustrative. The post-hoc sensitivity analysis
crosses four human-triage costs with four wrong-route costs, selecting one policy
per setting on calibration before one held-out test evaluation. The grid broadens the
tested ratios but does not establish realistic costs for any organization.
Results use one public corpus, and
the LLM comparison is limited to the recorded prompts, label information,
provider endpoints, and query dates. Isotonic calibration lowers ECE but does not
create correctness-ranking information; the paper reports AUROC and tie-group
AURC beside ECE. No jointly trained learning-to-defer method is evaluated.

Code is MIT-licensed. Dataset rights remain with the upstream source. Paper and
paper-derived material are governed by the applicable IEEE electronic copyright
agreement.

The builder is byte-reproducible when repeated with the same source tree, Git
state label, Python/platform identity, and installed-package set. Those environment
facts are embedded deliberately, so builds made in different environments are
expected to have different archive bytes even when the scientific payload agrees.
