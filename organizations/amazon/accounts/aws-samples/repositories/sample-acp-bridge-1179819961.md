# aws-samples/sample-acp-bridge

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-acp-bridge](https://github.com/aws-samples/sample-acp-bridge)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-acp-bridge/blob/main/README.md)
- README blob SHA: 81cac6628bb269e2d1c30d25fc9582eac89f2df9
- README bytes captured: 21356
- README truncated at capture limit: False
- Repository ID: 1179819961
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

将本地 CLI agent（Kiro CLI、Claude Code 等）通过 ACP 协议 HTTP API 对外暴露的桥接服务 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:22:37+00:00

### Short excerpt (up to 300 words)

> ╔══════════════════════════════════════════════════════════════╗ ║ ║ ║ Native ACP protocol support: cd acp-bridge cp config.yaml.example ┌──────────┐ HTTP JSON req Python >= 3.12 uv **Legend:** ✅ Integrated —

### README headings

- ACP Bridge
- Architecture
- Features
- Agent Compatibility Matrix
- Changelog
- Project Structure
- Prerequisites
- Quick Start
- Edit config.yaml with your settings
- Docker Quick Start
- 1. Prepare config
- Edit config.yaml with your settings
- 2. Edit docker/light/docker-compose.yml
- Uncomment volume mounts for the agents you have installed
- 3. Set environment variables (pick one method)
- Method A: .env file (recommended, works with sudo)
- Edit docker/light/.env with your tokens
- Method B: inline env vars
- 4. Build and run
- Check logs
- Codex + LiteLLM Setup
- Install
- Codex CLI
- LiteLLM proxy
- Configure Codex
- ~/.codex/config.toml
- Configure LiteLLM
- ~/.codex/litellm-config.yaml
- Start LiteLLM
- Data Flow

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> ╔══════════════════════════════════════════════════════════════╗ ║ ║ ║

### Features and capabilities: Features

> Native ACP protocol support:

### Getting started and usage: Quick Start

> cd acp-bridge cp config.yaml.example

### Architecture and design: Architecture

> ┌──────────┐ HTTP JSON req

### Technology and requirements: Prerequisites

> Python >= 3.12 uv

### Limitations and security: Agent Compatibility Matrix

> **Legend:** ✅ Integrated —

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 70,791 |
| Shell | 49,976 |
| HTML | 23,089 |
| Dockerfile | 3,477 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: acp-sdk, pyyaml
- docker/light/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 45
- Forks at capture: 6
- Last updated: 2026-09-17T05:44:05Z
- Last pushed: 2026-06-23T17:31:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-acp-bridge)
- [README](https://github.com/aws-samples/sample-acp-bridge/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-acp-bridge/issues)
- [Releases](https://github.com/aws-samples/sample-acp-bridge/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
