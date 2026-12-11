# aws-samples/sample-system-freeze

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-system-freeze](https://github.com/aws-samples/sample-system-freeze)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-system-freeze/blob/main/README.md)
- README blob SHA: bd69a5fec68b4c1ab9cd56548de070956628b9be
- README bytes captured: 3094
- README truncated at capture limit: False
- Repository ID: 1143251534
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Linux kernel module that uses stop_machine() to freeze all CPUs for a specified duration, useful to simulate system behavior when impacted by hardware or virtualization noise (for ex. SMIs, steal-time, etc.).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:44:34+00:00

### Short excerpt (up to 300 words)

> Load the module: sudo

### README headings

- system-freeze - System Freeze Kernel Module
- Building
- Fedora
- Amazon Linux 2
- Amazon Linux 2023
- Ubuntu
- Build the module
- Usage
- Example
- Set duration to 100ms
- Trigger the delay (freezes all CPUs for 100ms)
- Read current duration
- Periodic Freezing
- Set duration once
- Trigger freeze every 5 seconds (Ctrl+C to stop)
- Verifying System Freeze with the Monitor
- How the Monitor Works
- Build the Monitor
- Basic Verification Test
- Start monitor (runs for 10 seconds, reports events > 400ms)
- Wait for monitor to start
- Trigger a 500ms freeze

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> Load the module: sudo

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 4,999 |
| Shell | 2,299 |
| Makefile | 342 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-01-30T12:39:11Z
- Last pushed: 2026-01-30T12:39:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-system-freeze)
- [README](https://github.com/aws-samples/sample-system-freeze/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-system-freeze/issues)
- [Releases](https://github.com/aws-samples/sample-system-freeze/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
