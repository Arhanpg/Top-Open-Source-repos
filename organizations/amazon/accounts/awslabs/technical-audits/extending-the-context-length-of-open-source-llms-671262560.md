# awslabs/extending-the-context-length-of-open-source-llms

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/extending-the-context-length-of-open-source-llms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:43:12+00:00

## Project purpose

This repository contains sample code to make it easier to extend the context length of the Falcon 40B model. Please read the blog post for further instructions.

## Why this project is used

This repository contains sample code to make it easier to extend the context length of the Falcon 40B model. Please read the blog post for further instructions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, Cuda, Shell, Dockerfile, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, bitsandbytes, chainlit, decord, fastapi, gradio, huggingface_hub, loguru, openai, pydub, torch, torchaudio, transformers
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: falconlite/custom-tgi-ecr/build.sh, falconlite/custom-tgi-ecr/layers.py, falconlite/custom-tgi-ecr/sagemaker-entrypoint.sh, falconlite/script/docker_build.sh

## Setup and usage

- Getting Started: See the medium blog post:
- Getting Started: https://medium.com/@chenwuperth/extend-the-context-length-of-falcon40b-to-10k-85d81d32146f

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/extending-the-context-length-of-open-source-llms/blob/main/README.md
- README SHA: 3268fde45a4995ee3323d7c8ea4ec9b516670d6f
- Manifests: falconlite2/Dockerfile, falconlite/custom-tgi-ecr/Dockerfile, falconlite/script/Dockerfile, long-llava-qwen2-7b/local_demo/requirements.txt, megabeam-mistral-7b/va/requirements.txt, MistralLite/tgi-custom/Dockerfile
- Sampled source files: falconlite/custom-tgi-ecr/build.sh, falconlite/custom-tgi-ecr/layers.py, falconlite/custom-tgi-ecr/sagemaker-entrypoint.sh, falconlite/script/docker_build.sh
- Git tree state: captured
- Evidence fingerprint: 00b61842c2f38b84f7ce2b26550d5b618deb8270389fb4b615d23cbff4080901

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
