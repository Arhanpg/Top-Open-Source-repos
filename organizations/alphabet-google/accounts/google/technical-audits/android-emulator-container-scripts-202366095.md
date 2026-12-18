# google/android-emulator-container-scripts

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-emulator-container-scripts
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:01:22+00:00

## Project purpose

This is a set of minimal scripts to run the emulator in a container for various systems such as Docker, for external consumption. Requires Python 3.10 or newer.

## Why this project is used

This is a set of minimal scripts to run the emulator in a container for various systems such as Docker, for external consumption

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, JavaScript, Shell, Dockerfile, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/cli, @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/react, @types/react-dom, Jinja2, PyYAML, aiohttp, appdirs, babel-core, babel-jest, babel-loader, babel-polyfill, click, colorlog, console-menu, docker, google-protobuf, grpcio, jest, jest-environment-jsdom, loglevel, prop-types, protobuf, protoc-gen-js, react, react-docgen-markdown-renderer, react-dom, resize-observer-polyfill, tqdm, typescript, websockets, yalc
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: js/src/index.ts, js/emulator/index.js, gateway/src/videobridge_gateway/__init__.py, gateway/src/videobridge_gateway/gateway_server.py

## Setup and usage

- Quick Start with Hosted Containers: We host a set of pre-built container images in a public Google Artifact
- Quick Start with Hosted Containers: Registry. See REGISTRY.MD for full details.
- Quick Start with Hosted Containers: You can launch a hosted container immediately without building from source:
- Quick Start with Hosted Containers: -e ADBKEY="$(cat ~/.android/adbkey)" \
- Quick Start with Hosted Containers: --publish 8554:8554/tcp \
- Quick Start with Hosted Containers: --publish 5555:5555/tcp \
- Quick Start with Hosted Containers: us-docker.pkg.dev/android-emulator-268719/images/30-google-x64:30.1.2
- Quick Start with Hosted Containers: Connect ADB to the container once started:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-emulator-container-scripts/blob/master/README.md
- README SHA: c805d1fbf0e08e3a47b86777f4143b7f281ab61e
- Manifests: pyproject.toml, gateway/pyproject.toml, gateway/setup.py, js/Makefile, js/package.json, emu/templates/Dockerfile
- Sampled source files: js/src/index.ts, js/emulator/index.js, gateway/src/videobridge_gateway/__init__.py, gateway/src/videobridge_gateway/gateway_server.py
- Git tree state: captured
- Evidence fingerprint: 7639d46b7391af035555e6eaa62e047b591aacc6857e0831bcf64a42916911c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
