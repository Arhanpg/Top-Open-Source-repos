# Tencent/BlazerML-tvm

- Catalogue company: Tencent catalogue repository
- GitHub account: [Tencent](https://github.com/Tencent)
- Repository: https://github.com/Tencent/BlazerML-tvm
- Default branch inspected: TPAT
- Repository ID: 464327715
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected implementation/documentation files inspected; no build, tests, deployment, device integration or model runtime executed.
- Confidence: high for documented features/source changes; medium for stack/target compatibility.

## Project purpose

This repository contains an Apache TVM machine-learning compiler codebase under the Tencent organization, with a `TPAT` branch carrying operator/frontend changes. TVM is a compiler stack for optimizing and deploying deep-learning workloads across CPU, GPU and other accelerator backends.

## Why this project is used

Compiler and model-deployment engineers use the TVM codebase to import models, represent computations in Relay/TIR, lower operators into target-specific kernels and generate runtime modules for deployment. The inspected TPAT branch adds image-sampling functionality and ONNX frontend support relevant to model graphs that contain GridSample.

## Core features

- **TVM compiler and operator infrastructure:** The repository retains the Apache TVM architecture, including Relay operators, TOPI tensor operators, TIR and runtime/compiler components.
- **Affine-grid generation:** The TPAT branch registers a Relay `image.affine_grid` operator that generates a normalized sampling grid from a batch of 2D affine matrices.
- **2D and 3D GridSample support:** The branch adds Relay `image.grid_sample` and TOPI implementations for 4D and 5D input tensors, producing sampled outputs from normalized grids.
- **Interpolation methods:** The GridSample operator documents nearest, bilinear and bicubic interpolation modes, with bilinear/trilinear semantics depending on dimensionality.
- **Out-of-bound padding modes:** GridSample supports zero padding, border-value padding and reflection padding for sampling coordinates outside the normalized grid.
- **Coordinate alignment and layout:** The API exposes `align_corners` and supports NCHW/NCDHW layouts; output shape is inferred from the grid dimensions and input layout.
- **ONNX frontend mapping:** The ONNX frontend maps opset-16 GridSample nodes to the Relay image.grid_sample operator, transposing grid tensors to the internal NCHW/NCDHW conventions.
- **OneHot behavior patch:** A separate TPAT commit changes ONNX OneHot conversion by commenting out the negative-index normalization step, with the commit message stating the aim is consistency with TensorFlow.

## Technology stack

- Languages: C++, Python, CUDA/CUDA-oriented backend code, CMake, Java (JVM integration module)
- Frameworks/libraries: Apache TVM compiler stack; Relay IR; Tensor IR (TIR); TOPI operator library; ONNX frontend; TVM runtime and target backends
- Dependencies: LLVM/toolchain dependencies for supported targets, Python scientific stack for model import/tests, ONNX package for ONNX model conversion, JVM module dependencies declared in jvm/pom.xml
- Build/package tools: CMake; Ninja/Make; Python package metadata in pyproject.toml; Maven for JVM module; TVM target-specific code generation toolchains
- Runtimes: Python for frontend/model conversion and test scripts; Native C++ runtime modules; target runtime depends on backend/device
- Databases/storage: Not established / not applicable
- Infrastructure: CPU/GPU/accelerator target toolchains; actual support depends on TVM build configuration
- Platforms: Linux-oriented source build; deployment targets depend on compiled TVM backends and runtime configuration

## Setup and usage

- Use the `TPAT` branch rather than assuming the repository's default branch contains identical changes; the catalogue dossier records that the reviewed custom GridSample and OneHot changes are branch-specific.
- Follow the Apache TVM build guide to configure LLVM and the desired hardware backends, then build the native C++ compiler/runtime with CMake and the project-specific build configuration.
- For model import, use the Python Relay frontend and ONNX converter; opset-16 GridSample nodes are mapped to the branch's Relay `image.grid_sample` implementation.
- Use `relay.image.affine_grid` to build a normalized sampling grid from affine matrices, and `relay.image.grid_sample` with method, layout, padding_mode and align_corners values for sampled feature maps.
- The repository includes Python tests for operator type inference and execution, including transform/operator test suites. The tests were inspected but not run.
- README, CMakeLists.txt, pyproject.toml, jvm/pom.xml, `src/relay/op/image/grid_sample.cc`, `python/tvm/topi/image/grid_sample.py`, ONNX frontend converter code and the relevant operator test file were inspected; no compiler build, operator test, model conversion or target execution was performed.

## Limitations and caveats

- The README describes the Apache TVM project rather than a separate BlazerML product; this dossier identifies the repository as a Tencent-catalogued TVM codebase and scopes its distinguishing changes to the inspected `TPAT` branch.
- TVM is a compiler framework, not a turnkey model-serving product; supported operations and target devices depend on the selected frontend, compiler build options and backend code generators.
- The observed OneHot patch removes an earlier negative-index normalization step to match TensorFlow behaviour; compatibility should be validated against the intended ONNX/TensorFlow semantics and target models.
- GridSample implementation support and numerical behaviour depend on tensor ranks/layouts, interpolation method, padding mode and coordinate alignment; only code/docs/tests were inspected.
- No CMake build, Python package install, ONNX conversion, operator test, GPU kernel run or end-to-end model deployment was executed.

## Evidence and provenance

- Upstream README: https://github.com/Tencent/BlazerML-tvm/blob/TPAT/README.md
- README blob SHA recorded in catalogue evidence: `d96038d17804bc748ad091bf403f8cd0890151b9`
- Build/package metadata inspected: CMakeLists.txt, pyproject.toml, jvm/pom.xml
- Selected source/documentation files inspected: src/relay/op/image/grid_sample.cc, src/relay/attrs/image.h, python/tvm/topi/image/grid_sample.py, python/tvm/relay/frontend/onnx.py, tests/python/relay/test_op_level5.py, CMakeLists.txt, pyproject.toml
- Company/account mapping: verified in `config/company_accounts.csv`; repository-specific status, deprecation and branch caveats are stated above.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
