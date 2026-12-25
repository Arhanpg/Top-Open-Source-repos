# GoogleCloudPlatform/cloudrun-gpus-opencv-cuda-demo

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloudrun-gpus-opencv-cuda-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:33:45+00:00

## Project purpose

**crGPU** is simple demo that leverages GPUs on Cloud Run to accelerate OpenCV workloads with CUDA.

## Why this project is used

**crGPU** is simple demo that leverages GPUs on Cloud Run to accelerate OpenCV workloads with CUDA.

## Core features

- This sample demo uses Farneback algorithm for estimating optical flow. It supports both CPU and GPU (CUDA based) implementations from OpenCV.: This sample demo uses Farneback algorithm for estimating optical flow. It supports both CPU and GPU (CUDA based) implementations from OpenCV.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, JavaScript, CSS, HTML, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Werkzeug, numpy
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, entrypoint.sh, pipeline/cpu_pipeline.py, pipeline/gpu_pipeline.py

## Setup and usage

- Usage: Open the local or deployed url and select whether you want the video to be processed on the CPU or the GPU. Also select the post-processing effect and the resolution. Compare the stats for multiple resolutions to observe what improvments in performance GPUs bring.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloudrun-gpus-opencv-cuda-demo/blob/main/README.md
- README SHA: c0e83b6eec558d749797ddd90cd8904386644898
- Manifests: Dockerfile, requirements.txt
- Sampled source files: app.py, entrypoint.sh, pipeline/cpu_pipeline.py, pipeline/gpu_pipeline.py
- Git tree state: captured
- Evidence fingerprint: 1d44100fafeebcb6d5d7d4f29df5a4d241d1cd844aee46faf33e61677d0fb277

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
