# rapidsai/gputreeshap

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/gputreeshap
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:29:07+00:00

## Project purpose

GPUTreeShap is a cuda implementation of the TreeShap algorithm by Lundberg et al. [1] for Nvidia GPUs. It is a header only module designed to be included in decision tree libraries as a fast backend for model interpretability using SHAP values. GPUTreeShap also implements variants of TreeShap based on Taylor-Shapley interaction indices [2], and interventional probability instead of conditional probability [3].

## Why this project is used

GPUTreeShap is a cuda implementation of the TreeShap algorithm by Lundberg et al. [1] for Nvidia GPUs. It is a header only module designed to be included in decision tree libraries as a fast backend for model interpretability using SHAP values. GPUTreeShap also implements variants of TreeShap based on Taylor-Shapley interaction indices [2], and interventional probability instead of conditional probability [3].

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, CMake, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: benchmark/benchmark.py, benchmark/format_results.py, build.sh, ci/build_and_test.sh

## Setup and usage

- Memory usage: GPUTreeShap uses very little working GPU memory, only allocating space proportional to the model size. An application is far more likely to be constrained by the size of the dataset.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/gputreeshap/blob/main/README.md
- README SHA: e7f1aff7dbaf4af863d389d2305f821d6b15d199
- Manifests: CMakeLists.txt
- Sampled source files: benchmark/benchmark.py, benchmark/format_results.py, build.sh, ci/build_and_test.sh
- Git tree state: captured
- Evidence fingerprint: 4153c5fcfa03e9c4f1dfc7bc4a9937d09d1e44f638283d9dc3548f370b79e350

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
