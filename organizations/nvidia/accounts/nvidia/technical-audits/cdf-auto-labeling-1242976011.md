# NVIDIA/cdf-auto-labeling

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-auto-labeling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:19:41+00:00

## Project purpose

Auto-Labeling is the CDF workflow repository for turning raw image and video datasets into reusable annotation artifacts and training-ready outputs. It composes containerized stages for super resolution, detection and tracking, captioning, Visual QA, reasoning, 2D grounding, referring expressions, person-attribute search, and training export.

## Why this project is used

Auto-Labeling pipeline that turns raw video and images into fine-tuning-ready datasets via super-resolution, object detection and tracking, scene understanding, visual QA, reasoning, 2D grounding, referring expressions, visual-attribute search, and event-anomaly detection.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile, Standard ML, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: captioning, core, daft-validation, jsonschema, multi-storage-client, openai, opentelemetry-exporter-otlp, opentelemetry-instrumentation-logging, opentelemetry-instrumentation-openai-v2, opentelemetry-sdk, pydantic
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: services/captioning_service/src/captioning_service/main.py, services/detection_and_tracking_service/src/detection_and_tracking_service/main.py, services/event_and_person_attribute_search_service/src/event_and_person_attribute_search_service/main.py, services/example_service/src/example_service/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-auto-labeling/blob/main/README.md
- README SHA: 56a0ef6f82da9adec0a1d996af527365186408e7
- Manifests: Makefile, pyproject.toml, docker/media-base/Dockerfile, docker/media-base/pyproject.toml, packages/core/pyproject.toml, services/captioning_service/pyproject.toml
- Sampled source files: services/captioning_service/src/captioning_service/main.py, services/detection_and_tracking_service/src/detection_and_tracking_service/main.py, services/event_and_person_attribute_search_service/src/event_and_person_attribute_search_service/main.py, services/example_service/src/example_service/main.py
- Git tree state: captured
- Evidence fingerprint: f87fcdcd64af04bdf216eb8522b56290371f1c5c94e4ce823230e66e788fff35

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
