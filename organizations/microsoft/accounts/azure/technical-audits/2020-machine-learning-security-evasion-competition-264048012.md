# Azure/2020-machine-learning-security-evasion-competition

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/2020-machine-learning-security-evasion-competition
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-25T03:57:55+00:00

## Project purpose

The repository contains sample code for the 2020 Machine Learning Security Evasion Competition, divided into an `attacker` challenge and a `defender` challenge. Participation required registration and acceptance of the competition terms.

## Why this project is used

Historical sample code for the 2020 machine-learning security-evasion challenges. The README's challenge windows were in 2020; this is not evidence of a currently active competition.

## Core features

- **Attacker challenge sample:** the `attacker/` directory contains Python challenge code.
- **Defender challenge sample:** the `defender/` directory contains the separate Python defender implementation.
- **Challenge documentation:** the README records distinct attacker/defender challenge windows and competition participation requirements.
- **Container build evidence:** a Dockerfile is present for the defender component.

These are repository contents documented by the upstream README/tree. Challenge execution and present-day compatibility were not tested.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries and dependency clues: Flask, LightGBM, NumPy, Hyperopt, LIEF, Annoy, Click, Requests and tqdm appear in captured requirements evidence.
- Build/package tools: pip requirements files and Docker build configuration
- Runtimes: Python (exact version not established)
- Databases/storage: Not established
- Infrastructure: Docker configuration; no cloud provider established
- Platforms: Container-oriented workflow; supported host matrix not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: attacker/attacker/__main__.py, defender/defender/__main__.py, attacker/__init__.py, attacker/attacker/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- 2020 Machine Learning Security Evasion Competition: Guidelines on README format: https://review.docs.microsoft.com/help/onboard/admin/samples/concepts/readme-template?branch=master
- 2020 Machine Learning Security Evasion Competition: Guidance on onboarding samples to docs.microsoft.com/samples: https://review.docs.microsoft.com/help/onboard/admin/samples/process/onboarding?branch=master
- 2020 Machine Learning Security Evasion Competition: Taxonomies for products and languages: https://review.docs.microsoft.com/new-hope/information-architecture/metadata/taxonomies?branch=master
- 2020 Machine Learning Security Evasion Competition: This repository contains code samples for the 2020 Machine Learning Security Evasion Competition. Participants must register at https://mlsec.io and accept the terms of service in order to participate.

## Evidence and provenance

- README: https://github.com/Azure/2020-machine-learning-security-evasion-competition/blob/master/README.md
- README SHA: 2d8b7338e22281bd04c14d6fb1837ba25f4cdf14
- Manifests: attacker/requirements.txt, defender/Dockerfile, defender/requirements.txt
- Sampled source files: attacker/attacker/__main__.py, defender/defender/__main__.py
- Git tree state: captured
- Evidence fingerprint: 2ffdffb67b3866492d1cbd7e8431f785bb26f2dc8a1dbf14ffa171428ed40c7b

## Unverified / unknown

- README-backed feature summaries have been added; complete source-code behaviour has not been exhaustively reviewed.
- Build, runtime, deployment and security testing were not performed; unestablished stack categories remain unknown.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
