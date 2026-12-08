# microsoft/sentinel_environments

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/sentinel_environments](https://github.com/microsoft/sentinel_environments)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/sentinel_environments/blob/main/README.md)
- README blob SHA: 4bd6bd71220634ff9266ff89962618b576abc45d
- README bytes captured: 12360
- README truncated at capture limit: False
- Repository ID: 1096702821
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Environments that evolve over time to test monitoring and proactive scenarios.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:50:37+00:00

### Short excerpt (up to 300 words)

> *A benchmark for evaluating Set up local dependencies, **OS**: Linux (Ubuntu 20.04+),

### README headings

- Environments
- Quick Start
- 1. API server
- Build the SQLite databases from the JSONL catalogs (required on first setup,
- and whenever data/catalogs/ changes). The .db files are gitignored.
- 2. Frontend
- 3. Eval harness
- Wall-clock vs sim-clock exchange rate. 1.0 = real-time (default),
- >1 is faster, <1 is slower. See "Runtime tuning" below.
- Command to launch your agent. Placeholders are substituted per task:
- __TASK_URL__    - task start URL (a GET starts the simulation + redirects)
- __TASK_PROMPT__ - the task's natural-language prompt
- Use a list for direct execution, or a string for shell execution.
- Execute scenarios (resumable: tasks with an existing result are skipped)
- Optional: override the API URL from the config file
- Summarize a completed run as a per-task table + aggregate stats
- Dev mode
- Preload every environment
- Preload a single environment
- Runtime tuning
- How a scenario works
- System requirements
- Repository structure
- Regenerating synthetic media
- License
- Citation
- Authors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> *A benchmark for evaluating

### Getting started and usage: Quick Start

> Set up local dependencies,

### Technology and requirements: System requirements

> **OS**: Linux (Ubuntu 20.04+),

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 2,110,010 |
| Python | 538,821 |
| Shell | 17,539 |
| CSS | 3,348 |
| HTML | 1,266 |
| JavaScript | 1,006 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @playwright/test, @testing-library/jest-dom, @testing-library/react, @types/canvas-confetti, @types/jest, @types/matter-js, @types/react, @types/react-dom, @types/react-google-recaptcha, @types/styled-components, @vitejs/plugin-react, autoprefixer, axios, canvas-confetti, concurrently, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals
- server/requirements.txt (capture: captured) — dependency clues: fastapi, pydantic, python-multipart, pyyaml, requests, uvicorn
- data_generation/scripts/requirements.txt (capture: captured) — dependency clues: accelerate, diffusers, huggingface-hub, imageio, librosa, numpy, pillow, protobuf, safetensors, scipy, sentencepiece, soundfile, torch, torchvision, tqdm, transformers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 14
- Forks at capture: 6
- Last updated: 2026-10-27T01:33:02Z
- Last pushed: 2026-11-16T19:53:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/sentinel_environments)
- [README](https://github.com/microsoft/sentinel_environments/blob/main/README.md)
- [Issues](https://github.com/microsoft/sentinel_environments/issues)
- [Releases](https://github.com/microsoft/sentinel_environments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
