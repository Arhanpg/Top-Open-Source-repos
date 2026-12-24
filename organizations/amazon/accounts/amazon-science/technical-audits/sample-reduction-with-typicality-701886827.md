# amazon-science/sample-reduction-with-typicality

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/sample-reduction-with-typicality
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:44:26+00:00

## Project purpose

This package implements the algorithm describes in this paper. This paper introduces typicality for information retrieval (TIR) for down-sampling training data with high dimensional feature space. High dimensionality and data size are often blockers to fitting complex machine learning models in various domains. TIR allows for an efficient and explainable model training without compromising model performance. We leverage the notion of typicality, which is an empirically derived quantity that resembles probability. We use prototypes, which are the local peaks of the typicality as well as of the data density in a pre-processing step, as a way to extract most information from the training data. We apply the proposed approach for three different models on simulated data as well as real industry data sets. Our results indicate that the downsampled dataset, obtained by our method, retains infor

## Why this project is used

This package implements the algorithm describes in this paper. This paper introduces typicality for information retrieval (TIR) for down-sampling training data with high dimensional feature space. High dimensionality and data size are often blockers to fitting complex machine learning models in various domains. TIR allows for an efficient and explainable model training without compromising model performance. We leverage the notion of typicality, which is an empirically derived quantity that resembles probability. We use prototypes, which are the local peaks of the typicality as well as of the data density in a pre-processing step, as a way to extract most information from the training data. We apply the proposed approach for three different models on simulated data as well as real industry data sets. Our results indicate that the downsampled dataset, obtained by our method, retains infor

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy, pandas, scikit-learn, scipy
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/sample_reduction_with_typicality/__init__.py, src/sample_reduction_with_typicality/sample_reduction_with_typicality.py, setup.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/sample-reduction-with-typicality/blob/main/README.md
- README SHA: d2c60d9cc8a17e0eb0d01fa4e7813ddd9aec0da8
- Manifests: requirements.txt, setup.py
- Sampled source files: src/sample_reduction_with_typicality/__init__.py, src/sample_reduction_with_typicality/sample_reduction_with_typicality.py, setup.py
- Git tree state: captured
- Evidence fingerprint: c19f62edc16ad428e3ee6f4876e48825ca13dbe1f61474cf498c47db23e416f0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
