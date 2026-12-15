# amazon-science/characterizing-measuring-linguistic-drift

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/characterizing-measuring-linguistic-drift
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:45:15+00:00

## Project purpose

Experiments assessing different drift metrics in their ability to predict NLP model performance on novel data. Drift metrics can be computed for any text datasets, and the full experiments (e.g. model fine-tuning) can be run for any sequence classification task. Steps 2a, 2b, and 2c below can be run largely independently from one another, unless otherwise specified (e.g. if only the model-agnostic metrics are desired, then 2b can be omitted). The specific drift outputs from step 2 do not need to be understood in detail, because they will be compiled automatically in step 3a. More detailed usage for each script can be found in the Python script file headers.

## Why this project is used

Experiments assessing different drift metrics in their ability to predict NLP model performance on novel data. Drift metrics can be computed for any text datasets, and the full experiments (e.g. model fine-tuning) can be run for any sequence classification task. Steps 2a, 2b, and 2c below can be run largely independently from one another, unless otherwise specified (e.g. if only the model-agnostic metrics are desired, then 2b can be omitted). The specific drift outputs from step 2 do not need to be understood in detail, because they will be compiled automatically in step 3a. More detailed usage for each script can be found in the Python script file headers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: datasets, huggingface_hub, matplotlib, matplotlib-base, nltk, numpy, pandas, python, pytorch, regex, sacremoses, scikit-learn, scipy, spacy, statsmodels, tokenizers, tqdm, transformers, wheel
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: compile_amazon_reviews_years.py, compile_drift_metrics.py, compile_frequencies_ngrams.py, compute_cosine_metrics.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/characterizing-measuring-linguistic-drift/blob/main/README.md
- README SHA: 2640508e66819ff854eba8192aa97c866f583ef3
- Manifests: requirements.txt
- Sampled source files: compile_amazon_reviews_years.py, compile_drift_metrics.py, compile_frequencies_ngrams.py, compute_cosine_metrics.py
- Git tree state: captured
- Evidence fingerprint: 6fed24259d9ccf8bc6eaaabb10b1ec5414cffbf3772b273859d8eb3f46c1c088

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
