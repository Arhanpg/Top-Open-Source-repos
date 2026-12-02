# apple/coremltools

- Company: Apple
- GitHub account: [apple](https://github.com/apple)
- Repository: https://github.com/apple/coremltools
- Default branch inspected: main
- Repository ID: 95862535
- License: BSD-3-Clause
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected relevant implementation files inspected; no build, tests, device/runtime integration, cloud operation or deployment executed.
- Confidence: high for README/source-described features; medium for environment/dependency interpretation.

## Project purpose

coremltools is Apple's Python package for creating, examining, converting, saving and testing machine-learning models in the Core ML model formats. It provides converters from supported training frameworks into Core ML neural-network or ML Program representations.

## Why this project is used

Machine-learning developers use it to take trained models from supported frameworks, convert them to Core ML for integration into Apple-platform apps, inspect/modify model specifications and validate conversion or prediction behaviour on supported Apple platforms.

## Core features

- **TensorFlow and PyTorch conversion:** The `coremltools.convert` entry point accepts TensorFlow 1/2 models and PyTorch TorchScript or exported programs, then converts them into supported Core ML model formats.
- **Multiple conversion frontends and backends:** The MIL converter registry includes TensorFlow, TensorFlow 2, PyTorch and internal MIL frontends, with neural-network and ML Program output backends.
- **Core ML model file creation:** The package writes models in Core ML `.mlmodel` / `.mlpackage` formats and provides model utilities to load, save and inspect model specifications.
- **Model input/output configuration:** Conversion options define tensor/image inputs, outputs, shapes, data types, classifier configuration and minimum deployment target.
- **Compute-unit and precision configuration:** The API includes compute-unit options (all available units, CPU only, CPU plus GPU) and conversion/compute precision options such as FP16.
- **Model metadata and state access:** The MLModel API exposes model specification/feature information, metadata and state read/write operations for stateful models.
- **Native Python/C++ support libraries:** The CMake project builds MLModel/protobuf-related native libraries and Python bindings for model storage/package functionality; Apple-specific Core ML bindings are built when Core ML frameworks are available.
- **Source build and test tooling:** The repository includes scripts and Make targets for building wheels, documentation, protobuf sources, linting and running fast/slow test suites.

## Technology stack

- Languages: Python, C++17, C, Objective-C++, CMake, Shell, Objective-C
- Frameworks/libraries: Apple Core ML framework (native prediction/runtime integration on supported Apple platforms); TensorFlow 1/2 converter frontends; PyTorch converter frontend; MIL intermediate representation
- Dependencies: NumPy >=1.14.5, protobuf >=3.1.0, SymPy, tqdm, packaging, attrs >=21.3.0, cattrs, pyaml, bundled protobuf/pybind11 components
- Build/package tools: setuptools / Python packaging; CMake 3.10.2+; C++17-compatible compiler (GCC 9+ recommended); Conda/Miniconda or Anaconda; Zsh for the documented build scripts; scripts/build.sh and scripts/test.sh
- Runtimes: Python package supports a broad range of Python versions; setup.py classifiers list Python 3.7–3.14; C++17 for native source builds
- Databases/storage: Not established / not applicable
- Infrastructure: 
- Platforms: Python development environments on macOS and Linux; Core ML model execution/prediction on supported Apple platforms; platform-specific native bindings

## Setup and usage

- Install the Python package through the documented package installation path, then use `coremltools.convert` with a supported TensorFlow or PyTorch model and explicitly configure model inputs/output and deployment target as needed.
- For source builds, follow BUILDING.md: install CMake, Miniconda/Anaconda, Zsh and a C++17-capable compiler, then run `scripts/build.sh` with the desired Python version and `scripts/test.sh` for the test workflow.
- The build scripts support Python 3.7–3.14 options, while the current `setup.py` package classifiers list supported Python versions through 3.14; choose a version supported by the specific released package and native dependencies.
- Use the resulting `.mlmodel` or `.mlpackage` in an Apple app through Core ML/Xcode; actual prediction support is platform-specific and is not the same as conversion on a non-Apple host.
- README, setup.py, BUILDING.md, CMakeLists.txt, converter entry point, MIL converter registry, model API and BSD license file were inspected; no package installation, CMake build, model conversion or prediction was run.

## Limitations and caveats

- Model conversion support depends on source-framework version, operator coverage, model structure and selected Core ML deployment target; an arbitrary TensorFlow/PyTorch model is not guaranteed to convert without changes.
- The ability to convert or inspect a model in Python does not imply that Core ML model prediction is supported on every host OS; native Core ML execution depends on supported Apple platforms/frameworks.
- Building from source requires a C++17 toolchain, CMake, Python/Conda environment and native dependencies; optional Core ML Python bindings depend on Apple system frameworks being available.
- The repository's current development version and package compatibility should not be confused with a specific released coremltools version; pin a published version for reproducible application builds.
- No wheel was built, tests run, model converted, Core ML prediction executed or deployment on an Apple device performed.

## Evidence and provenance

- Upstream README: https://github.com/apple/coremltools/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `2e12b0a22523e2c10bb34cef86327adac3a506df`
- Primary build/package documentation: setup.py, CMakeLists.txt, BUILDING.md
- Selected implementation/documentation files inspected: setup.py, BUILDING.md, CMakeLists.txt, coremltools/converters/_converters_entry.py, coremltools/converters/mil/converter.py, coremltools/models/model.py, coremltools/version.py, LICENSE.txt
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, runtime, security, deployment or performance audit.
