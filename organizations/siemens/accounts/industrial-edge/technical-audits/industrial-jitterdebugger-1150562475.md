# industrial-edge/industrial-jitterdebugger

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/industrial-jitterdebugger
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:09:54+00:00

## Project purpose

This app can be used by device builders to validate a device's real-time behavior and serves as an example for developing real-time applications on Industrial Edge. It measures the jitter for a synthetic workload under system stress and displays the results.

## Why this project is used

An example Industrial Edge real-time app that helps device builders validate real-time behavior by measuring and visualizing jitter under system stress.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: altair, attrs, blinker, cachetools, certifi, charset-normalizer, click, contourpy, cycler, flake8, flask, fonttools, gitdb, gitpython, idna, itsdangerous, jinja2, jsonschema, jsonschema-specifications, kiwisolver, markupsafe, matplotlib, mccabe, narwhals, numpy, packaging, pandas, pillow, protobuf, pyarrow, pycodestyle, pydeck, pyflakes, pyparsing, pyproject-hooks, python-dateutil, pytz, pyyaml, referencing, requests, rpds-py, six, smmap, streamlit, tenacity, toml, tornado, typing-extensions, tzdata, urllib3, watchdog, werkzeug
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: industrial_jitterdebugger/jitter.py, industrial_jitterdebugger/runner_service.py, industrial_jitterdebugger/stress.py, industrial_jitterdebugger/webui.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/industrial-jitterdebugger/blob/main/README.md
- README SHA: 8e291505eb50bec1ebac24a57870c4b2dcd0918e
- Manifests: Makefile, pyproject.toml, requirements.txt, docker/Dockerfile
- Sampled source files: industrial_jitterdebugger/jitter.py, industrial_jitterdebugger/runner_service.py, industrial_jitterdebugger/stress.py, industrial_jitterdebugger/webui.py
- Git tree state: captured
- Evidence fingerprint: 25edd49472e2eeb59c30bb5fea1951f1c356a7476bf4eb5e96e6d2d2ea8ca16c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
