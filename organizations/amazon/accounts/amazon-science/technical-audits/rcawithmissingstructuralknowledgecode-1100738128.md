# amazon-science/RCAWithMissingStructuralKnowledgeCode

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/RCAWithMissingStructuralKnowledgeCode
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:00:33+00:00

## Project purpose

This project includes the implementations of the experiments in the paper

## Why this project is used

This project includes the implementations of the experiments in the paper

## Core features

- **Synthetic data generation** via random SCM generation followed by anomaly injection.: **Synthetic data generation** via random SCM generation followed by anomaly injection.
  - Evidence: README.md#📌 Features
- **Multiple experiment modes**:: **Multiple experiment modes**:
  - Evidence: README.md#📌 Features
- vary_graph_size: Fix anomaly strength, vary graph size.: vary_graph_size: Fix anomaly strength, vary graph size.
  - Evidence: README.md#📌 Features
- vary_anomaly_strength: Fix graph size, vary anomaly strength.: vary_anomaly_strength: Fix graph size, vary anomaly strength.
  - Evidence: README.md#📌 Features
- pro_rca: Run domain-specific RCA experiments: pro_rca: Run domain-specific RCA experiments
  - Evidence: README.md#📌 Features
- sock_shop: Run methods on semi-synthetic Sock-shop 2 dataset (Pham et al. 2024, Root Cause Analysis for Microservice System based on Causal Inference: How Far A: sock_shop: Run methods on semi-synthetic Sock-shop 2 dataset (Pham et al. 2024, Root Cause Analysis for Microservice System based on Causal Inference: How Far Are We?, https://dl.acm.org/doi/10.1145/3691620.3695065)
  - Evidence: README.md#📌 Features
- **Evaluation** of multiple algorithms:: **Evaluation** of multiple algorithms:
  - Evidence: README.md#📌 Features
- IT anomaly score ordering (this paper): IT anomaly score ordering (this paper)
  - Evidence: README.md#📌 Features
- Smooth traversal (this paper): Smooth traversal (this paper)
  - Evidence: README.md#📌 Features
- Traversal (e.g. Liu et al. 2021, Microhecl: high-efficient root cause localization in large-scale microservice systems.): Traversal (e.g. Liu et al. 2021, Microhecl: high-efficient root cause localization in large-scale microservice systems.)
  - Evidence: README.md#📌 Features
- Cholesky-based methods (Li et al. 2024, Root cause discovery via permutations and cholesky decomposition): Cholesky-based methods (Li et al. 2024, Root cause discovery via permutations and cholesky decomposition)
  - Evidence: README.md#📌 Features
- Counterfactual attribution (Budhathoki et al. 2022, Causal structure-based root cause analysis of outliers): Counterfactual attribution (Budhathoki et al. 2022, Causal structure-based root cause analysis of outliers)
  - Evidence: README.md#📌 Features
- CIRCA (Li et al. 2022, Causal inference-based root cause analysis for online service systems with intervention recognition): CIRCA (Li et al. 2022, Causal inference-based root cause analysis for online service systems with intervention recognition)
  - Evidence: README.md#📌 Features
- RCD (Ikram et al. 2022, Root Cause Analysis of Failures in Microservices: RCD (Ikram et al. 2022, Root Cause Analysis of Failures in Microservices
  - Evidence: README.md#📌 Features
- ε-Diagnosis (Shan et al. 2019, ε-Diagnosis: Unsupervised and Real-time Diagnosis of Small- window Long-tail Latency in Large-scale Microservice Platforms): ε-Diagnosis (Shan et al. 2019, ε-Diagnosis: Unsupervised and Real-time Diagnosis of Small- window Long-tail Latency in Large-scale Microservice Platforms)
  - Evidence: README.md#📌 Features

## Technology stack

- Languages: Jupyter Notebook, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: dowhy, lingam, networkx, numpy, pandas, pingouin, profitops-rca, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, __init__.py, algorithms/__init__.py, algorithms/cholesky.py

## Setup and usage

- ⚙️ Installation: Create a conda environment:
- ⚙️ Installation: conda create -n rca-missing-knowledge python=3.10
- ⚙️ Installation: conda activate rca-missing-knowledge
- ⚙️ Installation: clone the repository and install dependencies:
- ⚙️ Installation: git clone git@github.com:amazon-science/RCAWithMissingStructuralKnowledgeCode.git
- ⚙️ Installation: cd RCAWithMissingStructuralKnowledgeCode
- ⚙️ Installation: pip install -r requirements.txt
- ⚙️ Installation: Install PyRCA dependency by cloning the repository and installing:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/RCAWithMissingStructuralKnowledgeCode/blob/main/README.md
- README SHA: 03387f8af083768f6eff18b6209e97a1eb38b62e
- Manifests: requirements.txt, algorithms/petshop_root_cause_analysis_main/code/requirements.txt
- Sampled source files: main.py, algorithms/__init__.py, algorithms/cholesky.py
- Git tree state: captured
- Evidence fingerprint: c4d13ea23effc7e158f60e17ec24f6a32c070f0fd9e13b3b96dccb0f361865fa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
