# aws-samples/sample-msk-zombie-broker-autoheal

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-msk-zombie-broker-autoheal](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal/blob/main/README.md)
- README blob SHA: acfce1c084c1f3460e1b7467085ba5deaccc122a
- README bytes captured: 13627
- README truncated at capture limit: False
- Repository ID: 1284727215
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:51:39+00:00

### Short excerpt (up to 300 words)

> git clone <this-repo> && A single **EventBridge rate(1 Managed MSK does **not**

### README headings

- msk-zombie-broker-autoheal
- Contents
- In plain words (the whole idea in 60 seconds)
- The problem in one paragraph (the technical version)
- Quickstart
- 1) See exactly what it would create — no AWS changes:
- 2) Deploy in OBSERVE-ONLY mode (detects + emails you, NEVER reboots):
- 3) Watch it scan, for a few days:
- 4) Confident? Enable automatic recovery (re-run without --observe-only):
- Remove everything it created:
- How it works
- Guardrails (always on)
- What it creates
- Least-privilege IAM
- Cost
- IaC alternative (AWS SAM)
- L0 — client hardening (do this too; zero migration)
- Structural cure (mid-term)
- Limitations & honesty
- Repo layout
- Tests
- offline (no AWS): 15 unit + regression tests
- live end-to-end (provisions a real MSK cluster, ~35 min, then tears it all down):
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> git clone <this-repo> &&

### Architecture and design: How it works

> A single **EventBridge rate(1

### Limitations and security: Limitations & honesty

> Managed MSK does **not**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 29,814 |
| Python | 21,980 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-25T04:43:41Z
- Last pushed: 2026-08-01T22:56:38Z
- Topics: amazon-eventbridge, amazon-msk, apache-kafka, auto-remediation, aws, aws-lambda, cloudwatch, observability, sample-code, self-healing

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal)
- [README](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal/issues)
- [Releases](https://github.com/aws-samples/sample-msk-zombie-broker-autoheal/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
