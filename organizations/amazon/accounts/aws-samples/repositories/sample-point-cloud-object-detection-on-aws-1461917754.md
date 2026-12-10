# aws-samples/sample-point-cloud-object-detection-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-point-cloud-object-detection-on-aws](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws/blob/main/README.md)
- README blob SHA: 564681bcde50e9e5cf392d08ca7fc6d52eaade2f
- README bytes captured: 71978
- README truncated at capture limit: False
- Repository ID: 1461917754
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how to detect objects in large 3D point clouds (E57, LAS/LAZ, PLY, KITTI) on Amazon EKS. Users sign in with Amazon Cognito and upload scans to Amazon S3; KEDA-scaled CPU and GPU workers run detection and track jobs in Amazon DynamoDB. Deploy it into your own AWS account with Terraform and Helm.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:18:38+00:00

### Short excerpt (up to 300 words)

> **Multi-format input**: E57, LAS, python3 -m pip install Input File (E57/LAS/LAZ/PLY/KITTI .bin) (cd /tmp/MinkowskiEngine && NVCC_APPEND_FLAGS=-DNVTX_DISABLE See CONTRIBUTING for more

### README headings

- Point cloud object detection on AWS
- Features
- Installation
- Install uv at the version CI and the Dockerfiles use. A pinned release from PyPI,
- rather than piping an install script that follows the latest release into a shell.
- Create a Python 3.12 virtual environment
- Install the pipeline (runs with stub backend for testing).
- This is the same set CI syncs, so a local run matches the pipeline: `io` carries the
- LAS/E57/PLY readers the test suite needs, `viz` carries matplotlib for scripts/visualize.py.
- --frozen installs exactly what uv.lock records, with its hashes.
- Optional: real ML inference (MMDetection3D)
- Compiles mmcv's CUDA ops against the torch above; MAX_JOBS limits parallel nvcc jobs.
- The sdist is checked against PyPI's SHA-256, and its C++ standard raised to the C++20
- torch 2.13's headers need.
- Install the pipeline without re-resolving the pinned stack
- Optional: MinkowskiEngine (for FCAF3D indoor model)
- The commit Dockerfile.gpu builds, fetched by SHA and checked, not the default branch
- Built with the setuptools the image builds it with, then back to the runtime version
- A wheel installed without dependencies: `setup.py install` would fetch packages itself
- Run with FCAF3D, the indoor detector
- Quick Start
- Detection with a model you trained (see "Commercially clean model")
- Basic detection with default settings (indoor mode, pretrained VoteNet; opt-in)
- Outdoor mode with custom confidence threshold
- KITTI velodyne .bin file (KITTI-trained PointPillars model)
- Indoor RGB point cloud (Livox, TLS, etc.) with FCAF3D ScanNet model
- Visualize Livox results
- Full config file
- Inspect a point cloud file
- CLI Reference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Multi-format input**: E57, LAS,

### Getting started and usage: rather than piping an install script that follows the latest release into a shell.

> python3 -m pip install

### Architecture and design: Architecture

> Input File (E57/LAS/LAZ/PLY/KITTI .bin)

### Technology and requirements: A wheel installed without dependencies: `setup.py install` would fetch packages itself

> (cd /tmp/MinkowskiEngine && NVCC_APPEND_FLAGS=-DNVTX_DISABLE

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,334,626 |
| TypeScript | 218,697 |
| HCL | 205,469 |
| Shell | 102,050 |
| JavaScript | 20,928 |
| Go Template | 17,525 |
| Dockerfile | 7,699 |
| HTML | 616 |
| CSS | 59 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: anyio, boto3, botocore, fastapi, httpx, hypothesis, laspy, matplotlib, numpy, orjson, pydantic, pydantic-settings, pye57, pyjwt, pyright, pytest, python-multipart, pyyaml, rich, ruff
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @react-three/drei, @react-three/fiber, @tanstack/react-query, @types/react, @types/react-dom, @types/three, @vitejs/plugin-react, autoprefixer, axios, cors, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, express, globals, postcss, react, react-dom, react-router-dom
- tools/local-aws/Dockerfile (capture: captured)
- tools/local-aws/pyproject.toml (capture: captured) — dependency clues: flask, flask-cors, moto

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-17T21:03:55Z
- Last pushed: 2026-12-01T20:20:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws)
- [README](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-point-cloud-object-detection-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
