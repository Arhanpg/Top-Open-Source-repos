# aws/deep-learning-containers

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/deep-learning-containers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:07:00+00:00

## Project purpose

Built, tested on real hardware, and security-patched by AWS. Free to use.

## Why this project is used

One stop shop for running AI/ML on AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile, JavaScript, Jinja, C
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, fabric, jinja2, mkdocs-autorefs, mkdocs-awesome-nav, mkdocs-macros-plugin, mkdocs-material, omegaconf, packaging, pre-commit, pytest, six
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/docker/autogluon/server.py, scripts/docker/whisperx/server.py, .github/actions/build-image/buildkitd.sh, .github/actions/build-image/compute_ci_tag.sh

## Setup and usage

- Quick Start: Pull from ECR Public with no AWS credentials, and serve an LLM on any GPU machine:
- Quick Start: docker run --gpus all -p 8000:8000 \
- Quick Start: public.ecr.aws/deep-learning-containers/vllm:server-cuda \
- Quick Start: --model openai/gpt-oss-20b
- Quick Start: curl http://localhost:8000/v1/chat/completions \
- Quick Start: -H "Content-Type: application/json" \
- Quick Start: -d '{"model": "openai/gpt-oss-20b", "messages": [{"role": "user", "content": "Hello!"}]}'
- Quick Start: Deploy the same model to an Amazon SageMaker AI endpoint

## Limitations and caveats

- Security and Support: - **Patching:** supported images are rebuilt about weekly. CVEs are fixed within 14 days (Critical), 28 days (High), or 180 days (Medium) of a fix
- Security and Support: becoming available. See the CVE Patching SLA.
- Security and Support: - **Lifecycle:** the Support Policy lists each framework version's
- Security and Support: - **Ubuntu images:** we cannot guarantee security patching on Ubuntu-based vLLM and SGLang images due to the lack of Ubuntu Pro licensing.
- Security and Support: Customers may continue using these images at their own discretion and risk. We recommend migrating to our Amazon Linux-based images.
- Security and Support: - **Reporting a vulnerability:** use the AWS vulnerability reporting page. Do not
- Security and Support: open a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/deep-learning-containers/blob/main/README.md
- README SHA: 9d4402e6210edfc2eb012fd523141e224e32426d
- Manifests: pyproject.toml, requirements.txt, docs/requirements.txt, test/requirements.txt, docker/autogluon/Dockerfile, docker/lambda/Dockerfile
- Sampled source files: scripts/docker/autogluon/server.py, scripts/docker/whisperx/server.py, .github/actions/build-image/buildkitd.sh, .github/actions/build-image/compute_ci_tag.sh
- Git tree state: captured
- Evidence fingerprint: 9fdb88809c88a8ad944ec393d2343a0ba1e9afdd629952d3f57effcc73a05ea8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
