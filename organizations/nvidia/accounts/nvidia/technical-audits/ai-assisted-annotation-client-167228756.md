# NVIDIA/ai-assisted-annotation-client

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/ai-assisted-annotation-client
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:13:25+00:00

## Project purpose

NVIDIA AI-Assisted Annotation SDK follows a client-server approach to integrate into an application. Clara Train SDK container on ngc.nvidia.com is generally available for download, annotation server is included in the package. Once a user has setup the AI-Assisted Annotation Server, user can use either C++ or Python client to integrate the SDK into an existing medical imaging application.

## Why this project is used

Client side integration example source code and libraries for AI-Assisted Annotation SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, CMake, C
- Frameworks/libraries: Unknown / not established
- Dependency names: SimpleITK, numpy
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpp-client/src/aiaautils.cpp, cpp-client/src/client.cpp, cpp-client/src/curlutils.cpp, cpp-client/src/imageinfo.cpp

## Setup and usage

- Quick Start: Follow the Quick Start guide to build/install AI-Assisted Annotation Client Libraries for C++ and run some basic tools to verify few important functionalities like *dextr3D*, *segmentation*, *fixPolygon* over an existing AI-Assisted Annotation Server.
- Quick Start: >C++ Client Library provides support for CMake project
- Quick Start: For installing py\_client:

## Limitations and caveats

- Supported Platforms: AI-Assisted Annotation is a cross-platform C++/Python Client API to communicate with AI-Assisted Annotation Server for NVIDIA and it officially supports:
- Supported Platforms: - macOS (High Sierra and above)
- Supported Platforms: - Windows (Windows 10)

## Evidence and provenance

- README: https://github.com/NVIDIA/ai-assisted-annotation-client/blob/master/README.md
- README SHA: 5ac26f712150e1107bf5e09fa9dbf22ee3876aff
- Manifests: CMakeLists.txt, setup.py, cpp-client/CMakeLists.txt, docs/Makefile, py_client/requirements.txt, slicer-plugin/CMakeLists.txt
- Sampled source files: cpp-client/src/aiaautils.cpp, cpp-client/src/client.cpp, cpp-client/src/curlutils.cpp, cpp-client/src/imageinfo.cpp
- Git tree state: captured
- Evidence fingerprint: dd3734b8d14b5eec0297a186448962ff8ab675c7a315f17c7799b23477b16d8d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
