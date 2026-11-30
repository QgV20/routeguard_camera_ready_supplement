# RouteGuard camera-ready claim-to-artifact ledger

Status: post-correction camera-ready working record, 2026-09-07  
Controlling numerical source: `camera_ready_results/claim_manifest.json`  
Independent receipt: `camera_ready_results/verification_receipt.json`

This ledger answers one question for every material empirical statement in the
paper: “Where did that number come from?” The JSON manifest controls whenever an
older table, script, website, or draft disagrees with it. The verifier recomputes
the manifest-controlled primary claims from source inputs; it does not merely
compare copied tables. The secondary analyses identified below have their own
frozen artifacts and checks and are outside the receipt's stated scope.

## Integrity anchors

| Artifact | SHA-256 | Role |
|---|---|---|
| `camera_ready_results/claim_manifest.json` | `6de734612144d7e7cc72d56a0862a72a84eab755502e3fa39864b6625cc755db` | Camera-ready numerical source of truth |
| `camera_ready_results/verification_receipt.json` | `36ad8e907a06beadab1b220f38003019fafbe551e0bfb53e81e9087ce5fc4a27` | Independent verification of manifest-controlled fields: 102 checks passed |
| `private_review_time_archives/routeguard_ictai2026_overleaf.zip` | `292cea4e68d502b78a90c7f8e69311400a3a56ad64317448306951fc59c84a7b` | Privately retained immutable review-time source archive; legacy input, not a camera-ready deliverable and not redistributed |
| `private_review_time_archives/routeguard_supplementary.zip` | `0a6f50688c1330617a89e4548222d786240f220ad7cdef5e40c8d8d80b28baba` | Privately retained immutable review-time supplementary archive; legacy input, not a camera-ready deliverable and not redistributed |
| `routeguard.tex` | `30e0ffc7a1ce1d2f3c0b53507f9e952277fcec82faf4d144a0ae2ebe9f4790fe` | Post-correction camera-ready manuscript source; final references balanced with `\IEEEtriggeratref{15}` |
| `references.bib` | `64d8869bcec9cb5a23d58f4d066f3c80de7deca7ebbc7866f0d68b00bf3d59f7` | Post-audit camera-ready bibliography |
| `routeguard.pdf` | `bc18908c271a99f5bc6ec8b9ad5a1802f14469f81f823cee07cbecfdaf669391` | Post-correction nine-page local PDF candidate; conference footer pending author kit |
| `routeguard_ictai2026_camera_ready_source.zip` | `4f88b1d6abacfba616816af622f7a36d8d7a60ddabb07d48dd14575b17a21c66` | Five-file source package; clean-extraction compilation is required after each rebuild |

The public supplement cannot contain its own outer ZIP hash without changing
that hash. Its final checksum is therefore recorded in the action plan and must
also accompany the tagged release/deposit. If the author kit supplies a footer,
the PDF, TeX, source-ZIP, and external supplement checksums must all be refreshed;
the review-time hashes above remain unchanged.

## Dataset and experimental protocol

| Paper claim | Value | Authoritative field or artifact | Validation |
|---|---:|---|---|
| Corpus size / classes | 47,837 / 8 | `claim_manifest.json:scope` and dataset input | Verifier loads the hashed CSV |
| Dataset SHA-256 | `044fdace…dd4d4` | `claim_manifest.json:inputs.dataset` | Hash rechecked by verifier |
| Train/calibration/test sizes | 33,486 / 4,784 / 9,567 | `claim_manifest.json:split.sizes` | Split regenerated with seed 42 |
| Split hashes | `6de9968f…`, `904fe172…`, `f0f7e179…` | `claim_manifest.json:split.hashes` | Hashes rechecked by verifier |
| LLM test subset | stratified 1,000, seed 42 | Minimal frozen inputs under `artifacts/ictai2026/llm_inputs`, named in `claim_manifest.json:inputs.llm_bundle_files` | Every listed input is hashed; projection removes legacy test-minimizing metadata without changing vectors |
| LLM calibration subset | stratified 500 per prompted condition | Frozen run config and per-ticket isotonic artifacts | Calibration/test IDs are disjoint |
| Default cost model | `(correct, triage, wrong)=(0,1,5)` | `claim_manifest.json:scope.cost_model` | Explicitly labelled illustrative |
| Post-hoc cost sensitivity | `triage∈{0.5,1,1.5,2}`, `wrong∈{2,5,10,20}`, `correct=0`; thresholds `0.01–0.99` | `claim_manifest.json:scope.cost_parameter_sensitivity` | One policy per setting selected on calibration and evaluated once on test |
| Bootstrap | 1,000 paired resamples, seed 1337, percentile 95% | `claim_manifest.json:scope.bootstrap` | Reported ratio recomputed within each resample |

Descriptive corpus statistics (median 175 characters, class sizes 13,617 and
1,760, and 7.74× imbalance) come from the hashed dataset. They are not inferential
results.

## Classification and confidence claims

| Paper location / claim group | Retained values | Authoritative source |
|---|---|---|
| Table `tab:results`, four non-LLM rows | LR `0.847/0.842/0.107`; SVM `0.863/0.864/0.046`; RF `0.818/0.806/0.182`; DistilBERT `0.877/0.874/0.041` | `claim_manifest.json:classical_predeclared_grid` fields `test_accuracy`, `test_macro_f1`, and `test_ece_10_equal_width_bins`; independently recomputed by `scripts/verify_camera_ready_manifest.py` from the frozen inputs |
| Table `tab:subsample` | LR `0.847`; SVM `0.867`; RF `0.804`; DistilBERT `0.879` | `artifacts/ictai2026/table_ii_common_subset.json`, SHA-256 `a83ad16a…26a38`; recompute with `scripts/baselines_on_llm_subsample.py`; projection provenance in `scripts/prepare_camera_ready_table_ii_inputs.py` |
| Table `tab:results`, eight LLM rows | Accuracy/Macro-F1, ECE raw/isotonic, correctness AUROC, tie-group AURC | `claim_manifest.json:llm_confidence_metrics`, including independently recomputed `macro_f1` from the hashed Table-II true-label projection and frozen prediction vectors; exported as `camera_ready_results/llm_confidence_metrics.csv` |
| LLM ECE range and relative change | raw `[0.332,0.594]`; isotonic `[0.014,0.049]`; 86–98% lower | Same LLM-confidence manifest section | Interpreted only as probability-level calibration |
| GPT-4o-mini few-shot degeneracy | raw score `1.000`, isotonic `0.480`, AUROC `0.500→0.500`, AURC `0.541→0.541` | Same LLM-confidence manifest section | Unique-score counts and metrics recomputed from per-ticket rows |
| Mixed and LLM-only agreement table | ECE/AUROC for `M=9` and `M=8` | M8/M9 fields under `claim_manifest.json:llm_confidence_metrics` | `M=9` includes the supervised LR vote; `M=8` does not |

The manuscript deliberately does not infer that lower ECE creates ranking
information. AUROC and tie-group AURC are reported beside ECE for that reason.

## Cost and rejection claims

| Paper location / claim group | Retained values | Authoritative source |
|---|---|---|
| Headline LR operating point | calibration `τ=0.60`; test cost `0.7630→0.4725`; reduction `38.08%`, 95% CI `[35.67%,40.36%]`; absolute difference `-0.2906`, CI `[-0.3179,-0.2628]`; 6,742/9,567 routed; 70.47% coverage; 94.97% routed accuracy; wrong routes `15.26%→3.54%` | First row of `claim_manifest.json:classical_predeclared_grid`; `classical_operating_points.csv` |
| SVM operating point | `τ=0.70`; reduction `36.74%`, CI `[34.31%,39.15%]` | Same manifest/table |
| Random-forest operating point | `τ=0.60`; reduction `37.30%`, CI `[35.01%,39.52%]` | Same manifest/table |
| DistilBERT predeclared grid | `τ=0.90`; reduction `35.55%`, CI `[32.88%,38.24%]` | Same manifest/table |
| Dense DistilBERT sensitivity | calibration `τ=0.94`; test cost `0.4015`; reduction `34.73%` | `claim_manifest.json:distilbert_dense_grid_sensitivity` |
| LR dense top-probability comparator | `τ=0.65`; cost `0.4817`; reduction `36.88%`, CI `[34.24%,39.34%]`; coverage 65.21% | `claim_manifest.json:lr_rejection_comparators`; `lr_rejection_comparators.csv` |
| LR top-two margin comparator | `τ=0.43`; cost `0.4666`; reduction `38.85%`, CI `[36.48%,41.12%]`; coverage 68.55% | Same source |
| LR inverse-entropy comparator | `τ=0.44`; cost `0.5070`; reduction `33.56%`, CI `[30.85%,36.18%]`; coverage 68.28% | Same source |
| Fixed LLM break-even policy | analytic `τ=0.80`; 7/8 conditions route `0/1,000`; Haiku few-shot routes `19/1,000`, all correct, cost `0.981`, reduction vs defer-all `1.9%`, CI `[1.1%,2.8%]` | `claim_manifest.json:llm_fixed_break_even_policy`; `llm_fixed_break_even_policy.csv` |
| Post-hoc 16-setting LR cost sensitivity | A threshold is selected on calibration in 15/16 settings; on test the frozen policy beats both trivial policies in 14/16 settings, equals the lower-cost trivial policy at the `(2,2)` boundary, and is 0.2% costlier in one setting; all 14 positive ratio-bootstrap 95% CIs exclude zero | `claim_manifest.json:lr_cost_model_sensitivity`; `lr_cost_model_sensitivity.csv` |

No camera-ready deployment threshold is selected from test outcomes. The Haiku
result is explicitly low coverage. The primary finding remains conditional on
the illustrative `(0,1,5)` model; the separately labelled post-hoc grid broadens
the tested cost ratios but does not estimate realistic costs for any organization.

## Secondary robustness and diagnostic claims

These retained review-time analyses are frozen separately from the new
camera-ready manifest. Their scope is narrower and the paper labels them as
diagnostic or robustness checks.

| Claim group | Values | Frozen source and SHA-256 |
|---|---|---|
| Joint Llama prompt/output-budget sensitivity | Few-shot parse error `18.5%→0%`, accuracy `0.245→0.320`; zero-shot accuracy `0.345→0.250` | Packaged aggregate `outputs/ablation_llama_format__20260521_181614/paper_bundle/ablation_summary.md`, SHA-256 `28662c11…5362c8`, and `tables/table_2_classification.csv`; the review-time per-ticket raw JSON remains author-private because it contains ticket text |
| Alternate-provider robustness | Qwen zero `0.355→0.369`, few `0.447→0.459`; Llama few `0.255→0.409`, parse `15.1%→3.3%`; Llama zero `0.378→0.319`, parse `0→0.8%` | `outputs/unquantized_qwen_llama__20260717_120926/paper_bundle/tables/table_2_classification.csv`, `a1b861b1…fc7e71`, and main LLM rows in the manifest; FP8/INT4/BF16 are provider-documented labels, while saved responses identify provider/model/date/settings but do not independently record numerical precision |
| Near-duplicate check | 8.3% have a near duplicate; 7.1% of random test has a train twin; neighbor-group-aware split leaves 26/14,458 (0.18%) residual cross-split twins; accuracy `0.850` vs random-split `0.847` | `outputs/near_duplicate_analysis_result.txt`, `c88e072e…b2c52`; generated by `scripts/near_duplicate_analysis.py` with a direct post-split nearest-neighbor audit |
| Error counts | Classical top confusions `191`, `153`, `130`; stated LLM failure counts | Classical counts: packaged aggregate `outputs/paper_headline_classical__20260521_153331/paper_bundle/tables/table_6_error_analysis.csv`, SHA-256 `90164a97…0f03ed`; LLM counts: frozen vectors under `claim_manifest.json:inputs.llm_bundle_files`, aligned with `inputs.llm_common_labels`; aggregation code is in the repository |

The `outputs/…` paths above identify the code workspace. Only files explicitly
described as packaged are in the public release archive; items marked
author-private are retained only for provenance and are not redistributed.

## Publication and public-site consistency rule

- The reproducibility artifact series has the stable concept DOI
  `https://doi.org/10.5281/zenodo.22609128`. Published version v1.0.0
  (`10.5281/zenodo.22609129`) predates the 16-setting analysis. A new artifact
  version containing the rebuilt supplement must be published before the revised
  camera-ready package is submitted. The IEEE paper DOI and Xplore record remain
  pending and must not be conflated with the artifact DOI.
- Before IEEE assigns the paper DOI: say “accepted at IEEE ICTAI 2026; archival
  record pending.” Do not invent or link a placeholder paper DOI.
- The repository and GitHub Pages are companion code/evidence, not the IEEE
  Version of Record and not an official IEEE/ICTAI site.
- Public numerical summaries may repeat a small, scoped headline, but must point
  to this ledger/manifest and must not reproduce the full paper as a substitute
  publication.
- Any future change to a material number requires regenerating the manifest,
  rerunning the verifier, updating this ledger, and sweeping the manuscript,
  README, site, and archive together.
