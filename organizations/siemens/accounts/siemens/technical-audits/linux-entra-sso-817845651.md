# siemens/linux-entra-sso

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/linux-entra-sso
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:47:47+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright 2024 Siemens AG SPDX-License-Identifier: MPL-2.0 -->

## Why this project is used

Browser plugin for Linux to SSO on Microsoft Entra ID using a locally running microsoft identity broker (Intune).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python, Makefile, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/account.js, src/app-state.js, src/background.js, src/broker.js

## Setup and usage

- Installation: The extension consists of two parts:
- Installation: - a host program that communicates with the Microsoft Identity Broker via DBus
- Installation: - a WebExtension that injects the acquired tokens into the corresponding requests
- Installation of Host Tooling: 1. Clone this repository:
- Installation of Host Tooling: $ git clone https://github.com/siemens/linux-entra-sso.git
- Installation of Host Tooling: 2. Run the local install command (for the intended target):
- Installation of Host Tooling: $ # Firefox & Thunderbird
- Installation of Host Tooling: $ make local-install-firefox

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/linux-entra-sso/blob/main/README.md
- README SHA: 5edb911aa7ac3e8847fdcd0ddda15327917c6e8e
- Manifests: Makefile
- Sampled source files: src/account.js, src/app-state.js, src/background.js, src/broker.js
- Git tree state: captured
- Evidence fingerprint: f4823ab883bd72eadf257e47ff56d274a960697faebc4fcd6b9a2760ed4ded5d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
