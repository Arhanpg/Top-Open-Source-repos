# aws-samples/sample-robotic-cellsim-tools

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-robotic-cellsim-tools](https://github.com/aws-samples/sample-robotic-cellsim-tools)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-robotic-cellsim-tools/blob/main/README.md)
- README blob SHA: 4d7cd3e0620ac098c2d76fc0503a2155f18f913d
- README bytes captured: 11057
- README truncated at capture limit: False
- Repository ID: 1275206562
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Rust binaries for assembling, validating, and driving simulation scenes of multi-robot industrial cells in Isaac Sim

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:25:37+00:00

### Short excerpt (up to 300 words)

> robotic-cellsim-tools ===================== A set **Rust 1.75+** — install

### README headings

- Prerequisites
- Build first
- git clone <this repo>
- cd robotic-cellsim-tools
- The tools at a glance
- `urdf-robo-dresser` — merge a robot arm with an end-effector tool
- `robo-fitting-room` — compose a multi-robot cell into an Isaac stage
- `robo-ros-runner` — replay a captured timeline onto the live sim
- `robo-zenoh-bridge` — drive Isaac across hosts (Zenoh → DDS)
- on the Isaac host
- then on the R3 host, per the printed banner:
- Repo layout
- Documentation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> robotic-cellsim-tools ===================== A set

### Technology and requirements: Prerequisites

> **Rust 1.75+** — install

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 807,982 |
| TypeScript | 166,269 |
| JavaScript | 129,402 |
| CSS | 24,468 |
| HTML | 9,220 |
| Shell | 5,096 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- robo-fitting-room-vscode/package.json (capture: captured) — dependency clues: @types/node, @types/vscode, fast-check, typescript, vitest
- robo-fitting-room/Cargo.toml (capture: captured) — dependency clues: axum, clap, env_logger, http, include_dir, log, mime_guess, pathdiff, pretty_assertions, proptest, reqwest, serde, serde_json, serde_yaml, tempfile, thiserror, tokio, tower, tower-http, tracing
- robo-ros-runner/Cargo.toml (capture: captured) — dependency clues: axum, clap, csv, env_logger, log, pretty_assertions, reqwest, robo-fitting-room, ros2-client, serde, serde_json, serde_yaml, tempfile, thiserror, tokio, tower, tower-http, tracing, tracing-subscriber, urdf-robo-dresser
- robo-zenoh-bridge/Cargo.toml (capture: captured) — dependency clues: clap, env_logger, log, robo-ros-runner, serde, serde_json, thiserror, zenoh
- urdf-robo-dresser-vscode/package.json (capture: captured) — dependency clues: @types/node, @types/vscode, fast-check, typescript, vitest
- urdf-robo-dresser/Cargo.toml (capture: captured) — dependency clues: axum, clap, env_logger, include_dir, log, mime_guess, parry3d, pretty_assertions, proptest, quick-xml, reqwest, serde, serde_json, sha2, tempfile, thiserror, tokio, toml, tower, tower-http

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-19T07:16:39Z
- Last pushed: 2026-10-18T14:51:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-robotic-cellsim-tools)
- [README](https://github.com/aws-samples/sample-robotic-cellsim-tools/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-robotic-cellsim-tools/issues)
- [Releases](https://github.com/aws-samples/sample-robotic-cellsim-tools/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
