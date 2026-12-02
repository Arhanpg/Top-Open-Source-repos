# NVIDIA/Audio2Face-3D-SDK

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/Audio2Face-3D-SDK
- Default branch inspected: main
- Repository ID: 1034647520
- Licence: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/dependency metadata and selected implementation files inspected; no build, test, runtime, API call, deployment, inference or benchmark execution.
- Confidence: high for README/source-described features; medium for dependency and platform interpretation.

## Project purpose

NVIDIA Audio2Face-3D-SDK (Audio2X SDK) is a high-performance C++/CUDA toolkit with two main components: Audio2Emotion for speech emotion classification and Audio2Face for audio-driven 3D facial animation using regression- or diffusion-based geometry generation.

## Why this project is used

Developers use the SDK to integrate audio-driven facial animation and emotion signals into real-time or batch character/virtual-avatar pipelines, including multiple simultaneous audio tracks and downstream facial geometry/blendshape processing.

## Core features

- **Audio2Emotion inference:** The Audio2Emotion API provides executor interfaces that emit emotion result tensors with track indices and current/next-frame timestamps through callbacks.
- **Audio2Face geometry generation:** The Audio2Face geometry executor exposes skin geometry, tongue geometry, jaw transform and eye rotation outputs, delivered through a results callback.
- **Regression and diffusion executors:** The samples show both regression geometry executor bundles and diffusion geometry executor bundles for face animation.
- **Blendshape output path:** The public API also exposes blendshape executors and host/device callback result paths for blendshape weights.
- **Interactive and multi-track processing:** The README documents interactive and batch processing modes and multi-track audio support; executor parameters include CUDA streams and track counts.
- **Unified Audio2X shared library:** The build combines Audio2Emotion, Audio2Face and common utilities into an `audio2x` shared library (`audio2x.dll` or `libaudio2x.so`) with public headers.
- **CUDA and TensorRT acceleration:** The CMake project enables CUDA and locates TensorRT; README describes GPU acceleration and a faster-than-real-time processing target.
- **Samples, unit tests and benchmarks:** The repository includes sample executors, test executables and benchmark targets for Audio2Emotion and Audio2Face.

## Technology stack

- Languages: C++17, CUDA C++, Python (model download/test-data scripts), Shell and batch scripts
- Frameworks/libraries: CUDA Toolkit; TensorRT; Audio2X SDK; Audio2Emotion SDK; Audio2Face SDK
- Dependencies: AudioFile, Benchmark, Cnpy, CXXOPTS, Eigen3, GoogleTest, MagicEnum, nlohmann_json, ReflCpp, TbtSVD, TensorRT, ZLIB, PyTorch 2.7.1 (CUDA 12.8 or fallback CPU wheel), ONNX, NumPy, SciPy, Hugging Face Hub
- Build/package tools: CMake 3.24+; CMake build scripts; Ninja (optional); MSBuild / Visual Studio 2022+ on Windows; g++ and Make on Linux; Git LFS; Python pip for model/test-data utilities
- Runtimes: C++17 runtime and CUDA 12.8–<13.0 (12.9 recommended); TensorRT 10.13–<11.0; Python 3.8–3.10 for utility scripts
- Databases/storage: Not established / not applicable
- Infrastructure: NVIDIA GPU with CUDA support; Hugging Face gated model repository for Audio2Emotion model downloads
- Platforms: Windows 10/11; Linux Ubuntu 20.04+; NVIDIA GPU; README recommends 8GB+ host RAM, 4GB+ GPU memory and 10GB+ storage

## Setup and usage

- Install an NVIDIA driver and CUDA Toolkit 12.8–<13.0 (12.9 recommended), TensorRT 10.13–<11.0, CMake, Git and Git LFS. Use Visual Studio 2022+ on Windows or g++/Make on Linux.
- Clone the repository, run `git lfs pull`, then run `fetch_deps.bat` or `fetch_deps.sh` for the selected build type.
- Set `TENSORRT_ROOT_DIR` and, when needed, `CUDA_PATH`; build with `build.bat all release` or `./build.sh all release`, or configure CMake manually.
- Create a Python 3.8–3.10 environment and install `deps/requirements.txt` to download model assets and generate test data.
- Audio2Emotion model assets are gated on Hugging Face; accept the model licence and authenticate with a Hugging Face token before downloading the documented model.
- Run the provided unit tests or sample executors through `run_sample.bat` / `run_sample.sh`; these are documented setup steps only—no build, model download, GPU inference or benchmark was performed in this audit.

## Limitations and caveats

- The SDK requires an NVIDIA GPU with compatible CUDA and TensorRT versions; CPU-only environments cannot exercise the documented GPU inference path.
- Audio2Emotion model files are gated and require accepting the Hugging Face model licence and providing authenticated access.
- The Python dependencies are for model downloads and test-data generation; the core SDK itself is a native C++/CUDA library.
- The README's faster-than-real-time and 60-FPS statements are maintainer-described performance claims, not independently verified results.
- No build, CUDA kernel execution, audio inference, face-animation output, test suite or performance benchmark was run.

## Evidence and provenance

- Upstream README: https://github.com/NVIDIA/Audio2Face-3D-SDK/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `78dd7a9c75e1842f76e2321a2cdba7248c5bbf00`
- Build/dependency manifests inspected: CMakeLists.txt, deps/requirements.txt
- Selected implementation files inspected: audio2emotion-sdk/include/audio2emotion/executor.h, audio2emotion-sdk/source/samples/sample-a2e-executor/main.cpp, audio2face-sdk/include/audio2face/executor.h, audio2face-sdk/source/samples/sample-a2f-executor/main.cpp, CMakeLists.txt
- Company/account mapping: verified in `config/company_accounts.csv`; project-specific attribution and licensing caveats are recorded above.
- This is a manual README/manifest/selected-source review, not an exhaustive code, build, test, security, deployment or performance audit.
