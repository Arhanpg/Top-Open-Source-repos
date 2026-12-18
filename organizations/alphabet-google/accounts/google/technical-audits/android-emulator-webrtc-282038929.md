# google/android-emulator-webrtc

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-emulator-webrtc
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:08:46+00:00

## Project purpose

This package contains React components and utilities to display and interact with an Android Emulator from the browser. It is designed to interface with an Emulator Gateway using REST and WebSockets (removing gRPC-web and Envoy proxy requirements).

## Why this project is used

This package contains React components and utilities to display and interact with an Android Emulator from the browser. It is designed to interface with an Emulator Gateway using REST and WebSockets (removing gRPC-web and Envoy proxy requirements).

## Core features

- Display and interact with a remote Android Emulator over the web.: Display and interact with a remote Android Emulator over the web.
  - Evidence: README.md#Features
- Real-time WebRTC video and audio streaming.: Real-time WebRTC video and audio streaming.
  - Evidence: README.md#Features
- Fully interactive mouse, touch, and keyboard event forwarding.: Fully interactive mouse, touch, and keyboard event forwarding.
  - Evidence: README.md#Features
- Reconnection support with exponential backoff for WebSocket and WebRTC failures.: Reconnection support with exponential backoff for WebSocket and WebRTC failures.
  - Evidence: README.md#Features
- Native TypeScript support with built-in type definitions.: Native TypeScript support with built-in type definitions.
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, Makefile, Shell, Python, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/cli, @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/react, @types/react-dom, @vitejs/plugin-react, babel-core, babel-jest, babel-loader, babel-polyfill, google-protobuf, jest, jest-environment-jsdom, loglevel, prop-types, protoc-gen-js, react, react-docgen-markdown-renderer, react-dom, resize-observer-polyfill, typescript, vite, vite-plugin-terminal, yalc
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, emulator/index.js, example/src/App.tsx, example/src/main.tsx

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-emulator-webrtc/blob/master/README.md
- README SHA: f363a2ad2b7310570dd30a246c0648d3725e5605
- Manifests: Makefile, package.json, cloudbuilders/Dockerfile, example/package.json
- Sampled source files: src/index.ts, emulator/index.js, example/src/App.tsx, example/src/main.tsx
- Git tree state: captured
- Evidence fingerprint: 17e2804c234024d9d5d94bb3808b8d5b5bb6d639c92d089dd4259c03bf1b36a5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
