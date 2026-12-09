# aws-samples/sample-blitz-asr-oss

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-blitz-asr-oss](https://github.com/aws-samples/sample-blitz-asr-oss)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-blitz-asr-oss/blob/main/README.md)
- README blob SHA: a8dc880948fd744a24b9c36abf6f8f1915c7b8c3
- README bytes captured: 13739
- README truncated at capture limit: False
- Repository ID: 1291371793
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:00:25+00:00

### Short excerpt (up to 300 words)

> **3-Tier Model Routing**: Tier The easiest way to Request flow (solid) and Docker with NVIDIA GPU Application-level security with API

### README headings

- Blitz ASR
- Features
- Architecture
- Deployment Options
- HTTP API Mode
- Quick Start (Docker Compose)
- Copy environment config
- Build and start (first run: ~15-20 min for model downloads)
- Watch logs until "Application startup complete"
- Test transcription
- Test speaker diarization
- Quick Start (Manual)
- Build
- Run
- Test
- Interactive Notebooks
- API Endpoints
- POST /transcribe
- POST /diarize
- GET /health
- GET /metrics
- Speaker Diarization
- Setup
- Inside the container (or during Docker build):
- Usage
- Via API
- Direct script (for testing)
- Performance
- Observability
- Metrics Endpoint

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **3-Tier Model Routing**: Tier

### Getting started and usage: Quick Start (Docker Compose)

> The easiest way to

### Architecture and design: Architecture

> Request flow (solid) and

### Technology and requirements: Requirements

> Docker with NVIDIA GPU

### Limitations and security: Security

> Application-level security with API

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 481,881 |
| Shell | 39,492 |
| Jupyter Notebook | 34,509 |
| Dockerfile | 12,659 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: aiohttp, fastapi, faster-whisper, huggingface-hub, mypy, nemo_toolkit, numpy, omegaconf, onnx-asr, onnxruntime-gpu, pydantic, pydantic-settings, pytest, pytest-asyncio, python-multipart, ruff, sentencepiece, soundfile, speechbrain, torch
- requirements.txt (capture: captured) — dependency clues: aiohttp, boto3, fastapi, nemo_toolkit, numpy, omegaconf, pydantic, pydantic-settings, soundfile, speechbrain, torch, torchaudio, transformers, uvicorn
- blitz/services/diarization/vendor/ctc_forced_aligner/pyproject.toml (capture: captured) — dependency clues: pre-commit, pytest, ruff, torchaudio
- blitz/services/diarization/vendor/ctc_forced_aligner/requirements.txt (capture: captured) — dependency clues: Unidecode, nltk, torch, torchcodec, transformers, uroman
- blitz/services/diarization/vendor/ctc_forced_aligner/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-03T14:06:57Z
- Last pushed: 2026-10-24T04:04:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-blitz-asr-oss)
- [README](https://github.com/aws-samples/sample-blitz-asr-oss/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-blitz-asr-oss/issues)
- [Releases](https://github.com/aws-samples/sample-blitz-asr-oss/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
