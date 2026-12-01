# amazon-science/LLM-Accuracy-Stats

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/LLM-Accuracy-Stats
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:42:35+00:00

## Project purpose

This repository contains the code for reproducing experiments from our ICLR 2026 paper on statistical detection of LLM model degradations using McNemar's test. We provide tools to detect whether accuracy changes in optimized models are due to actual degradation or evaluation noise.

## Why this project is used

Test optimized LLMs for degraded accuracy

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aggregation_script.py, continuous_aggregation_script.py, dataset_selection/mmlu_dataset_ablation_temp0.3.sh, dataset_selection/mmlu_dataset_ablation_true_model_kv_8.sh

## Setup and usage

- Installation: We recommend using uv: https://docs.astral.sh/uv/getting-started/installation/
- Installation: uv venv ~/venv_accuracy_paper --python 3.12 --seed
- Installation: source ~/venv_accuracy_paper/bin/activate
- Installation: pip install vllm==0.10.0 lm-eval[math,ifeval,sentencepiece]==0.4.8
- General Usage: We generally recommend to use our permutation-based tests, see Appendix D. For binary data those provide equivalent results to the direct McNemar tests, but generalize to non-binary data and multiple reruns.
- General Usage: > If you run the same samples multiple times through the model (say with non-zero temperature), first average the score for each example!
- General Usage: Then organize the per-sample scores in csv files. One file per task+model.
- General Usage: Then run the script with the following arguments:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/LLM-Accuracy-Stats/blob/main/README.md
- README SHA: 601cce94cc3c9376df8e802de4ab6033898a31f6
- Manifests: none
- Sampled source files: aggregation_script.py, continuous_aggregation_script.py, dataset_selection/mmlu_dataset_ablation_temp0.3.sh, dataset_selection/mmlu_dataset_ablation_true_model_kv_8.sh
- Git tree state: captured
- Evidence fingerprint: e97c43524bdaac5d4723b4f4fbb55cf284f6ec148d63d0589abb84d13ee286b8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
