---
repository: yzhao062/pyod
url: https://github.com/yzhao062/pyod
category: ai-machine-learning
subcategory: anomaly-detection
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: GitHub repository metadata, README.rst, pyproject.toml, requirements.txt and LICENSE inspected
---

# yzhao062/pyod

**GitHub:** [https://github.com/yzhao062/pyod](https://github.com/yzhao062/pyod)  
**Category:** AI and machine learning / anomaly detection  
**Default branch:** `master`  
**Audit status:** Manual static review of the canonical repository endpoint, Python package metadata, README and license. No detector benchmark or anomaly-analysis run was performed.

## Technology stack

- **Language/runtime:** Python 3.9+.
- **Core scientific stack:** NumPy, SciPy, Scikit-learn, Joblib, Numba and Matplotlib.
- **Optional model backends:** PyTorch, XGBoost, SUOD, Combo, PyThresh, Sentence Transformers, Hugging Face Transformers, Torch Geometric, Pillow, Librosa and SoundFile.
- **Agent integration:** Optional MCP dependency; package exposes CLI commands for installing the `od-expert` skill or starting an MCP server.
- **Packaging:** Setuptools via `pyproject.toml`; package name `pyod`; CLI entry point `pyod`.
- **License:** BSD 2-Clause.

## Core features

- Provides 61 documented anomaly/outlier detectors across tabular, time-series, graph, text, image and audio data, according to the current README.
- Retains the classic `fit` / `predict` / `decision_function` detector API.
- Adds ADEngine orchestration for profiling data, planning detection, selecting/building detectors, running detection and analyzing findings.
- Provides an `od-expert` skill for agent-driven investigation workflows.
- Optional MCP server exposes tools for detector knowledge, comparison, benchmark lookup, data profiling, planning, building detectors, running detection, analyzing results and explaining findings.
- README describes benchmark-backed routing with ADBench, TSB-AD, BOND and NLP-ADBench.
- Offers separate optional dependency groups so users can install detector families and modality support as required.

## Why and how it is useful

PyOD is useful for unsupervised and semi-supervised outlier detection, fraud/anomaly screening, time-series monitoring, data-quality inspection and exploratory anomaly analysis. Teams can use the classic estimator interface directly, ADEngine for detector planning/orchestration, or the optional agent/MCP layer for conversational investigation. Detector choice and thresholds still need to be validated against the target data and operational costs.

## Evidence and verification status

- [Upstream README](https://github.com/yzhao062/pyod/blob/master/README.rst)
- [Package metadata](https://github.com/yzhao062/pyod/blob/master/pyproject.toml)
- [Core requirements](https://github.com/yzhao062/pyod/blob/master/requirements.txt)
- [LICENSE](https://github.com/yzhao062/pyod/blob/master/LICENSE)
- [GitHub repository metadata](https://api.github.com/repos/yzhao062/pyod)
- Verified: canonical repository identity, default branch, README feature overview, package runtime/dependencies, optional integrations, CLI entry points and BSD-2-Clause license.
- **Version caveat:** The inspected default branch README describes PyOD 3's ADEngine and agentic capabilities. Older PyOD tutorials and pinned package releases may describe earlier APIs; check the installed release's docs before using newer commands.
- **Performance caveat:** README download counts, detector counts and benchmark-backed routing are project-published descriptions; this audit did not independently reproduce them.
- Not verified: detector quality, benchmark rankings, modality-specific model availability, MCP tool execution, CLI installation or production alerting behavior.
