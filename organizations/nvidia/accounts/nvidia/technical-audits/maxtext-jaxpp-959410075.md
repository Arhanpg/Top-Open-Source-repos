# NVIDIA/maxtext-jaxpp

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/maxtext-jaxpp
- Default branch: jaxpp/main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:59:50+00:00

## Project purpose

../jaxpp.README.md

## Why this project is used

Showcase JaxPP with MaxText

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: absl-py, accelerate, aqtp, array-record, blobfile, chex, cloud-accelerator-diagnostics, cloud-tpu-diagnostics, coverage, datasets, drjax, evaluate, fastapi, flax, gcsfs, google-api-python-client, google-cloud-aiplatform, google-cloud-mldiagnostics, google-cloud-monitoring, google-jetstream, grain, huggingface_hub, jax, jaxlib, jaxtyping, jsonlines, math-verify, ml-collections, ml-goodput-measurement, mlperf-logging, nltk, numpy, omegaconf, openai-harmony, optax, orbax-checkpoint, parameterized, pathwaysutils, pillow, pre-commit, protobuf, pydantic, pyink, pylint, pytest, pytype, pyyaml, qwix, rouge-score, sentencepiece, shortuuid, tensorboard-plugin-profile, tensorboardx, tensorflow, tensorflow-datasets, tensorflow-text, tiktoken, tokamax, transformers, uvicorn, uvloop
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dependencies/extra_deps/__init__.py, src/dependencies/scripts/build_maxtext_docker_image.py, src/dependencies/scripts/build_upload_colocated_python_image.sh, src/dependencies/scripts/docker_build_dependency_image.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/maxtext-jaxpp/blob/jaxpp/main/.github/README.md
- README SHA: 525f9bef8ca157ab792c66b2379c1b28abc65193
- Manifests: pyproject.toml, benchmarks/api_server/requirements.txt, src/dependencies/requirements/requirements.txt, src/dependencies/requirements/base_requirements/requirements.txt, src/maxtext/inference/mlperf/requirements.txt, src/maxtext/integration/vllm/setup.py
- Sampled source files: src/dependencies/extra_deps/__init__.py, src/dependencies/scripts/build_maxtext_docker_image.py, src/dependencies/scripts/build_upload_colocated_python_image.sh, src/dependencies/scripts/docker_build_dependency_image.sh
- Git tree state: captured
- Evidence fingerprint: dd66693436fb4962f68a3aeb6eefd1be481e101f7358465a8c1544f0adafabbb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
