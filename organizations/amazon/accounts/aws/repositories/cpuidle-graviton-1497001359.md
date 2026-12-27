# aws/cpuidle-graviton

- Company: Amazon
- GitHub account: [https://github.com/aws](https://github.com/aws)
- Mapping status: verified
- Repository: [aws/cpuidle-graviton](https://github.com/aws/cpuidle-graviton)
- Default branch: main
- README: [Open upstream README](https://github.com/aws/cpuidle-graviton/blob/main/README.md)
- README blob SHA: 7d50c94ccd1f40838cd04d1ade1ee4ab4998a4b2
- README bytes captured: 2087
- README truncated at capture limit: False
- Repository ID: 1497001359
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A cpuidle driver for AWS Graviton SOCs which adds a brief polling idle state before falling back to the default wfi (wait for interrupt) idle routine, to improve performance of latency sensitive workloads.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T21:17:02+00:00

### Short excerpt (up to 300 words)

> Install into /lib/modules/$(uname -r) The driver only registers

### README headings

- AWS Graviton cpuidle driver
- Requirements
- Build
- Install
- Manual Load
- Unit Test

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> Install into /lib/modules/$(uname -r)

### Technology and requirements: Requirements

> The driver only registers

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 14,616 |
| Shell | 1,786 |
| Makefile | 1,596 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: GPL-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-24T16:23:33Z
- Last pushed: 2026-12-14T23:02:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws/cpuidle-graviton)
- [README](https://github.com/aws/cpuidle-graviton/blob/main/README.md)
- [Issues](https://github.com/aws/cpuidle-graviton/issues)
- [Releases](https://github.com/aws/cpuidle-graviton/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
