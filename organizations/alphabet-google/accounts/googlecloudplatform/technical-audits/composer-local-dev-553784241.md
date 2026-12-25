# GoogleCloudPlatform/composer-local-dev

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/composer-local-dev
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:30:45+00:00

## Project purpose

Google Cloud Privacy Notice

## Why this project is used

Google Cloud Privacy Notice

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: argcomplete, attrs, click, colorlog, dependency-groups, distlib, docker, filelock, google-auth, google-cloud-artifact-registry, google-cloud-orchestration-airflow, humanize, importlib-metadata, nox, packaging, platformdirs, python-discovery, rich-click, typing-extensions, virtualenv, zipp
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: composer_local_dev/__main__.py, composer_local_dev/cli.py, .kokoro/linter/run_kokoro.sh, .kokoro/unit/kokoro_build.sh

## Setup and usage

- Prerequisites & Installation: 1. Make sure Podman is installed and running.
- Prerequisites & Installation: To install it, follow the Podman for Windows installation instructions in Podman documentation.
- Prerequisites & Installation: 2. Set **WSL 2** configuration (.wslconfig)
- Prerequisites & Installation: Before initializing your Podman machine, you MUST ensure **WSL 2** has a defined memory
- Prerequisites & Installation: and swap boundary. Without this, multi-container deployments can hit heavy memory spikes
- Prerequisites & Installation: during image extraction. Also it is important to set restriction for concurrent downloads limit.
- Prerequisites & Installation: Change or create file %USERPROFILE%\.wslconfig
- Prerequisites & Installation: max_concurrent_downloads = 2

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/composer-local-dev/blob/main/README.md
- README SHA: 79f2157e2766c195156e462be25e7c3ff5572af2
- Manifests: pyproject.toml, setup.py, docs/Makefile, .kokoro/tests/requirements.txt, tests/e2e/legacy_env/requirements.txt
- Sampled source files: composer_local_dev/__main__.py, composer_local_dev/cli.py, .kokoro/linter/run_kokoro.sh, .kokoro/unit/kokoro_build.sh
- Git tree state: captured
- Evidence fingerprint: db2bc80465deb4aeff85a7f737e9790557cc3ff902faf999f4467427d7da1eb9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
