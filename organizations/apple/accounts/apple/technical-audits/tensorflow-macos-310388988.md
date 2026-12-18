# apple/tensorflow_macos

- Company: Apple
- Account: apple
- Repository: https://github.com/apple/tensorflow_macos
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:43:19+00:00

## Project purpose

This pre-release delivers hardware-accelerated TensorFlow and TensorFlow Addons for macOS 11.0+. Native hardware acceleration is supported on M1 Macs and Intel-based Macs through Apple’s ML Compute framework.

## Why this project is used

TensorFlow for macOS 11.0+ accelerated using Apple's ML Compute framework.

## Core features

- tf.vectorized_map: tf.vectorized_map
  - Evidence: README.md#Unsupported TensorFlow Features
- Higher-order gradients: Higher-order gradients
  - Evidence: README.md#Unsupported TensorFlow Features
- Jacobian-vector products (aka. forwardprop): Jacobian-vector products (aka. forwardprop)
  - Evidence: README.md#Unsupported TensorFlow Features

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/download_and_install.sh, scripts/install_venv.sh

## Setup and usage

- INSTALLATION: An archive containing Python packages and an installation script can be downloaded from the releases.
- INSTALLATION: - To quickly try this out, copy and paste the following into Terminal:
- INSTALLATION: % /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/apple/tensorflow_macos/master/scripts/download_and_install.sh)"
- INSTALLATION: This will verify your system, ask you for confirmation, then create a virtual environment with TensorFlow for macOS installed.
- INSTALLATION: - Alternatively, download the archive file from the releases. The archive contains an installation script, accelerated versions of TensorFlow, TensorFlow Addons, and needed dependencies.
- INSTALLATION: % curl -fLO https://github.com/apple/tensorflow_macos/releases/download/v0.1alpha2/tensorflow_macos-${VERSION}.tar.gz
- INSTALLATION: % tar xvzf tensorflow_macos-${VERSION}.tar
- INSTALLATION: % cd tensorflow_macos

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/apple/tensorflow_macos/blob/master/README.md
- README SHA: 5bb3e13c8a71319a98afd37dc77ae35319695f78
- Manifests: none
- Sampled source files: scripts/download_and_install.sh, scripts/install_venv.sh
- Git tree state: captured
- Evidence fingerprint: 5d79748d28706c2969b8147a05cfc5629da263a2504d63a9df6e16848523bf93

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
