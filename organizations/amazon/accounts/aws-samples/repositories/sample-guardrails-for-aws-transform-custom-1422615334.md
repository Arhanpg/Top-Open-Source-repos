# aws-samples/sample-guardrails-for-aws-transform-custom

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-guardrails-for-aws-transform-custom](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom/blob/main/README.md)
- README blob SHA: d1fc61fbd2c4cdef2b8a2e2831c6de93a051b929
- README bytes captured: 22443
- README truncated at capture limit: False
- Repository ID: 1422615334
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:19:15+00:00

### Short excerpt (up to 300 words)

> By default, the AWS GET /api/greeting?name=<name> -> {"id": 1. **Clone the repository:** One command (npx cdk To build and run The main branch intentionally

### README headings

- greeting-service
- Architecture
- What it does
- Security posture
- Prerequisites
- Quick start
- Running the transformation with guardrails
- Control 1: Scope which tools run without asking
- Control 2: Separate the identity that runs from the identity that authors
- CI execution role: run transformations, cannot author them
- Confirm what the identity actually holds before trusting it
- Control 3: Cap what a run can spend
- Cap this run at 30 agent minutes
- Treat "budget reached" differently from "transformation failed"
- What Transform has cost this month
- Budget with an alert. Edit the address in guardrails/notifications.json first.
- A related setting: keep the run from teaching the service about your code
- Deployment details
- Default: the "before" app on main (Java 8, Spring Boot 1.5)
- The upgraded app: check out the branch the transformation produced first
- Project structure
- Troubleshooting
- License and attribution

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: A related setting: keep the run from teaching the service about your code

> By default, the AWS

### Features and capabilities: What it does

> GET /api/greeting?name=<name> -> {"id":

### Getting started and usage: Quick start

> 1. **Clone the repository:**

### Architecture and design: Architecture

> One command (npx cdk

### Technology and requirements: Prerequisites

> To build and run

### Limitations and security: Security posture

> The main branch intentionally

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 6,882 |
| Java | 3,201 |
| Dockerfile | 1,530 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pom.xml (capture: captured) — dependency clues: greeting-service, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-16T20:13:22Z
- Last pushed: 2026-10-16T20:12:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom)
- [README](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom/issues)
- [Releases](https://github.com/aws-samples/sample-guardrails-for-aws-transform-custom/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
