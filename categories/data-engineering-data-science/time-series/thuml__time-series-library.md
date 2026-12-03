---
repository: thuml/time-series-library
url: https://github.com/thuml/Time-Series-Library
category: data-engineering-data-science
subcategory: time-series
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, requirements.txt, MIT LICENSE and maintainer maintenance notice inspected
---

# thuml/time-series-library

**GitHub:** [https://github.com/thuml/Time-Series-Library](https://github.com/thuml/Time-Series-Library)  
**Category:** Data engineering and data science / deep time-series research library  
**Default branch:** `main`  
**Audit status:** Manual static review of the model benchmark/library, Python dependencies, task coverage and maintainer notice. No forecasting model, dataset preparation or benchmark was run.

## Technology stack

- **Language/framework:** Python with deep-learning and time-series packages.
- **Core dependencies:** NumPy, SciPy, scikit-learn, pandas, matplotlib, PyWavelets, Hugging Face Transformers and datasets.
- **Model integrations:** Requirements include Chronos, TiRex, TimesFM and uni2ts/GluonTS-related dependencies, alongside model-specific packages.
- **Project layout:** Data providers, models, layers, experiments, utilities, scripts and tutorial notebooks.
- **License:** MIT.

## Core features

- Provides model implementations and experiment scripts for long-term forecasting, short-term forecasting, imputation, anomaly detection and classification.
- Includes deep time-series architectures such as Autoformer, TimesNet, iTransformer, TimeMixer and TimeXer, with newer zero-shot forecasting integrations described in the README.
- Provides standardized data providers, experiment runners and scripts for comparing model implementations.
- Includes a published leaderboard and tutorial material.
- Supports research workflows in which a user can train/evaluate baseline models or add a new architecture to the common codebase.

## Why and how it is useful

TSLib is useful as a research codebase for comparing deep-learning approaches across common time-series tasks. It provides reusable baseline implementations and experiment scripts, making it easier to prototype a new architecture against existing research models. It is less suitable as a current, authoritative benchmark without updating the evaluation protocol and datasets.

## Evidence and verification status

- [Upstream README](https://github.com/thuml/Time-Series-Library/blob/main/README.md)
- [Requirements](https://github.com/thuml/Time-Series-Library/blob/main/requirements.txt)
- [LICENSE](https://github.com/thuml/Time-Series-Library/blob/main/LICENSE)
- [Repository model/source tree](https://github.com/thuml/Time-Series-Library/tree/main/models)
- Verified: task taxonomy, listed architectures, Python dependency set, model integrations, MIT license and maintainer notice.
- **Critical maintenance caveat:** The README's April 2026 notice says maintainers will not actively add new features due to limited bandwidth. It also warns that many original benchmark comparisons may no longer be meaningful for evaluating current research, while stating that baseline implementations remain correct.
- **Benchmark caveat:** The README leaderboard is dated March 2024. Do not treat it as a current model ranking or compare results without aligning datasets, splits, look-back windows, metrics and model versions.
- **Dependency caveat:** The requirements file includes many large model/runtime packages (including JAX and model-specific libraries). Installing everything may be unnecessary for a single experiment; use the minimal dependencies for the model being evaluated.
- Not verified: model reproduction, numerical accuracy, dataset availability, benchmark fairness, environment compatibility or GPU performance.
