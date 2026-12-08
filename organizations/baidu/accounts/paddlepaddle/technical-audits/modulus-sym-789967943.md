# PaddlePaddle/modulus-sym

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/modulus-sym
- Default branch: paddle
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:54:48+00:00

## Project purpose

> [!IMPORTANT] > This branch(paddle) experimentally supports Paddle backend + CINN compiler > as almost all the core code has been completely rewritten using the Paddle API. > > It is recommended to install **nightly-build(develop)** Paddle before running any code in this branch.

## Why this project is used

Framework providing pythonic APIs, algorithms and utilities to be used with Modulus core to physics inform model training as well as higher level abstraction for domain experts

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Cython, FyeldGenerator, accelerate, chaospy, ema-pytorch, gdown, gstools, h5py, hydra-core, joblib, kneed, mistune, notebook, numba, numpy-stl, opencv-python, pillow, pint, py-cpuinfo, pyDOE, pyvista, scikit-image, scikit-learn, scikit-mps, symengine, sympy, tensorboard, tensorboardX, tensorflow, termcolor, typing, vtk
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modulus/sym/__init__.py, modulus/sym/constants.py, modulus/sym/dataset/__init__.py, modulus/sym/dataset/continuous.py

## Setup and usage

- Installation: The recommended method for installing the latest version of Modulus Symbolic is using PyPi:
- Installation: pip install nvidia-modulus.sym
- Installation: Note, the above method only works for x86/amd64 based architectures. For installing Modulus Sym on Arm based systems using pip,
- Installation: Install VTK from source as shown here and then install Modulus-Sym and other dependencies
- Installation: pip install nvidia-modulus.sym --no-deps
- Installation: pip install "hydra-core>=1.2.0" "termcolor>=2.1.1" "chaospy>=4.3.7" "Cython==0.29.28" "numpy-stl==2.16.3" "opencv-python==4.5.5.64" \
- Installation: "scikit-learn==1.0.2" "symengine>=0.10.0" "sympy==1.12" "timm==0.5.4" "paddlepaddle-gpu" "transforms3d==0.3.1" \
- Installation: "typing==3.7.4.3" "pillow==10.0.1" "notebook==6.4.12" "mistune==2.0.3" "pint==0.19.2" "tensorboard>=2.8.0"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/modulus-sym/blob/paddle/README.md
- README SHA: 7ec6d0054e0b41fe1556232a9dc596270f08f055
- Manifests: Dockerfile, Makefile, pyproject.toml, docs/Makefile, examples/reservoir_simulation/2D/requirements.txt, examples/reservoir_simulation/3D/requirements.txt
- Sampled source files: modulus/sym/__init__.py, modulus/sym/constants.py, modulus/sym/dataset/__init__.py, modulus/sym/dataset/continuous.py
- Git tree state: captured
- Evidence fingerprint: 248aa8da4a5fa125e39a913e18dc3f1ae89f7b6613452abbce11a7a37a0a1582

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
