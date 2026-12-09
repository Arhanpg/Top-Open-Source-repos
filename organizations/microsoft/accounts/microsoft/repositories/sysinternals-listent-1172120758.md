# microsoft/Sysinternals-listent

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Sysinternals-listent](https://github.com/microsoft/Sysinternals-listent)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Sysinternals-listent/blob/main/README.md)
- README blob SHA: 6d2e79ba25b2f7f7ff506194db78020c47a79b8f
- README bytes captured: 9868
- README truncated at capture limit: False
- Repository ID: 1172120758
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sysinternals listent is a fast command-line tool to discover and list code signing entitlements for macOS executable binaries. It supports static scanning, real-time process monitoring, and background daemon operation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:49:24+00:00

### Short excerpt (up to 300 words)

> listent recursively scans directories Please see installation instructions entitlement_filters = [] Query

### README headings

- listent
- Overview
- Features
- Core Capabilities
- Install
- Development
- Operating Modes
- 1. Static Scan Mode (Default)
- Scan default locations (/usr/bin and /usr/sbin)
- Scan specific paths
- Filter by entitlement patterns
- JSON output for automation
- 2. Real-time Monitor Mode
- Monitor all new processes
- Monitor with custom polling interval
- Monitor specific entitlements only
- 3. Daemon Mode
- Run as daemon in foreground
- Daemon with custom config file
- How often to poll for new processes, in seconds (0.1 - 300.0)
- Start automatically when loaded by launchd (RunAtLoad)
- Filesystem paths to scan for running process binaries.
- Empty list = monitor processes from all paths.
- Entitlement patterns to match (glob syntax). Empty list = all entitlements.
- Examples: "com.apple.security.*", "*network*"
- View listent logs in real-time
- View recent logs
- Filter for errors only
- 4. Background Daemon Service
- Install and start daemon

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> listent recursively scans directories

### Getting started and usage: Install

> Please see installation instructions

### Limitations and security: Examples: "com.apple.security.*", "*network*"

> entitlement_filters = [] Query

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 339,946 |
| Shell | 5,339 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: anyhow, assert_cmd, chrono, clap, dirs, glob, libc, log, oslog, plist, predicates, rayon, serde, serde_json, signal-hook, sysinfo, tempfile, thiserror, time, tokio

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 6
- Forks at capture: 4
- Last updated: 2026-10-28T22:41:56Z
- Last pushed: 2026-11-04T17:26:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Sysinternals-listent)
- [README](https://github.com/microsoft/Sysinternals-listent/blob/main/README.md)
- [Issues](https://github.com/microsoft/Sysinternals-listent/issues)
- [Releases](https://github.com/microsoft/Sysinternals-listent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
