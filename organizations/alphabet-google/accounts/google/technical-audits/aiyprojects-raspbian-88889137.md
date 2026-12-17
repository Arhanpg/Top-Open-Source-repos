# google/aiyprojects-raspbian

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/aiyprojects-raspbian
- Default branch: aiyprojects
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:53:42+00:00

## Project purpose

This repository contains an easy-to-use Python API for the [AIY Vision Kit][aiy-vision] and [AIY Voice Kit][aiy-voice]. The code for all AIY kits is in the aiyprojects branch, and is included in images starting with aiyprojects-2017-12-18.img. The previous voicekit branch contains code just for the Voice Kit, and the master branch contains the original deprecated Voice Recognizer demo.

## Why this project is used

API libraries, samples, and system images for AIY Projects (Voice Kit and Vision Kit)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C, JavaScript, Jupyter Notebook, Makefile, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, recommonmark, sphinx, sphinx_rtd_theme
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aiy/vision/streaming/server.py, src/aiy/__init__.py, src/aiy/_buzzer.py, src/aiy/assistant/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/aiyprojects-raspbian/blob/aiyprojects/README.md
- README SHA: 326e564f586ca1f9cde5e0cbad4d298a5d37df92
- Manifests: Makefile, setup.py, docs/requirements.txt, drivers/aiy/Makefile, drivers/leds/Makefile, drivers/pwm/Makefile
- Sampled source files: src/aiy/vision/streaming/server.py, src/aiy/_buzzer.py
- Git tree state: captured
- Evidence fingerprint: 2fd6473e6be56b14baf70e3fbab1e7c1c61c619b2502e37c724b664dabbf2edf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
