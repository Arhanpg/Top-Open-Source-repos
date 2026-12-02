---
repository: tensorflow/tensorflow
url: https://github.com/tensorflow/tensorflow
category: ai-machine-learning
subcategory: deep-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, MODULE.bazel, Python lockfile inventory, root LICENSE and source-tree layout inspected
---

# tensorflow/tensorflow

**GitHub:** [https://github.com/tensorflow/tensorflow](https://github.com/tensorflow/tensorflow)  
**Category:** AI and machine learning / deep learning frameworks  
**Default branch:** `master`  
**Audit status:** Manual static review of the framework overview, Bazel module configuration, supported installation routes and license. No Bazel build or model execution was performed.

## Technology stack

- **Languages and APIs:** Stable Python and C++ APIs; the repository also contains device/runtime and language-binding code.
- **Core capabilities:** Tensor computation, neural-network training and inference, model development and deployment.
- **Build system:** Bazel with Bzlmod; `MODULE.bazel` declares the workspace's Bazel modules and pinned native dependencies.
- **Distribution:** PyPI packages, Docker images and source builds.
- **Hardware paths:** CUDA-enabled GPU installation is documented for Ubuntu and Windows; a CPU-only `tensorflow-cpu` package is available. Other devices such as DirectX and macOS Metal are supported through device plugins.
- **Python environment evidence:** The repository contains separate dependency lockfiles for Python 3.10 through 3.14.
- **License:** Apache-2.0.

## Core features

- End-to-end open-source platform for machine learning and neural networks.
- Python and C++ interfaces for building and executing ML workloads.
- GPU-enabled and CPU-only installation choices.
- Device-plugin ecosystem for supported non-CUDA accelerators.
- Docker distribution and source-build pathways.
- Tutorials and broader TensorFlow libraries/tools for model development and deployment.

## Why and how it is useful

TensorFlow is a full ML framework for building, training and deploying neural-network systems. It is relevant for production pipelines, research models and application deployments where its APIs, tooling and runtime ecosystem match the team's requirements. Its C++ API and deployment options can be useful in systems that need more than a Python-only training loop.

## Evidence and verification status

- [Upstream README](https://github.com/tensorflow/tensorflow/blob/master/README.md)
- [Bazel module configuration](https://github.com/tensorflow/tensorflow/blob/master/MODULE.bazel)
- [Root LICENSE](https://github.com/tensorflow/tensorflow/blob/master/LICENSE)
- Verified: framework purpose, stable API languages, documented package installation routes, GPU/device-plugin statements and Bazel module declaration.
- **Build caveat:** TensorFlow is a large Bazel/C++ repository. The README directs ordinary users to released packages and reserves source-build setup for users who specifically need it.
- Not verified: source compilation, hardware-specific kernels, model accuracy, accelerator benchmarks, package compatibility or deployment behavior.
