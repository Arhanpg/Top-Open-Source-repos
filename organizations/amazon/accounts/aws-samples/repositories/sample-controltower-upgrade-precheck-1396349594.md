# aws-samples/sample-controltower-upgrade-precheck

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-controltower-upgrade-precheck](https://github.com/aws-samples/sample-controltower-upgrade-precheck)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-controltower-upgrade-precheck/blob/main/README.md)
- README blob SHA: 2c1ef8552abb3eccfd22378d574483ee615f8f8c
- README bytes captured: 41529
- README truncated at capture limit: False
- Repository ID: 1396349594
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Read-only pre-upgrade check for AWS Control Tower landing zones - reports conditions that block or risk a landing zone update before you start one.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:32:24+00:00

### Short excerpt (up to 300 words)

> The tool runs from git clone <your-fork-url> sample-controltower-upgrade-precheck 1. **Discovery** — Finds Python 3.9+ and boto3 This tool reduces upgrade

### README headings

- AWS Control Tower Pre-Upgrade Precheck
- Table of Contents
- Overview
- What it checks
- Prerequisites
- Installation
- Usage
- From the management account, home Region (uses ambient credentials/role):
- Explicit Region / named profile:
- Emit a JSON report and also fail on WARNING (UNKNOWN already fails by default):
- Fallback only: force the shared account ids when the manifest lookup is unavailable
- Deeper scan — the opt-in checks compose, and are slower. Each one is described in
- "What it checks" above, with the APIs it calls and the severity it reports.
- On a landing zone that looks broken: find leftovers that collide on Repair/Reset
- Full flag reference, including the --color modes described below
- Exit codes (for pipeline gating)
- Sample output
- How it works
- Testing
- Limitations and scope
- FAQs
- Security
- Revisions
- Notices
- Authors
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The tool runs from

### Getting started and usage: Installation

> git clone <your-fork-url> sample-controltower-upgrade-precheck

### Architecture and design: How it works

> 1. **Discovery** — Finds

### Technology and requirements: Prerequisites

> Python 3.9+ and boto3

### Limitations and security: Limitations and scope

> This tool reduces upgrade

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 389,813 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 6
- Last updated: 2026-10-10T02:47:12Z
- Last pushed: 2026-10-01T15:18:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-controltower-upgrade-precheck)
- [README](https://github.com/aws-samples/sample-controltower-upgrade-precheck/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-controltower-upgrade-precheck/issues)
- [Releases](https://github.com/aws-samples/sample-controltower-upgrade-precheck/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
