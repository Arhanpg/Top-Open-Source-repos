# aws-samples/sample-platform-engineering-foundations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-platform-engineering-foundations](https://github.com/aws-samples/sample-platform-engineering-foundations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-platform-engineering-foundations/blob/main/README.md)
- README blob SHA: 913983b53ba7722001b3ea9f6e45376f1c9bdf63
- README bytes captured: 36173
- README truncated at capture limit: False
- Repository ID: 1337726254
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Infrastructure templates, hands-on labs, and automation for building Internal Developer Platforms on Amazon EKS with EKS Auto Mode, Argo CD, kro, ACK, Crossplane, Backstage, and CNOE.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:16:14+00:00

### Short excerpt (up to 300 words)

> This repository holds the The step-by-step walkthrough, with This environment is built

### README headings

- Platform Engineering Foundations on AWS
- There is a workshop that walks through this code
- Table of Contents
- Overview
- The Problem
- What You Will Build
- Repository Structure
- Getting Started
- Prerequisites
- 1. Clone the repository
- 2. Create the assets bucket and publish the assets
- Backstage build files + the Lambda archives the main stack references
- The hands-on lab trees. The IDE seeds ~/environment/{ack,kro,crossplane} from these
- Module 4: the legacy estate and the transformation definition
- 3. Deploy the platform stack
- 4. Deploy the browser IDE
- 5. Check the IDE
- ack  ack-adoption-transformation  crossplane  kro  legacy-iac
- Labs
- `labs/ack` - AWS Controllers for Kubernetes
- `labs/kro` - Kubernetes Resource Orchestrator
- `labs/crossplane` - Compositions and a Backstage catalog
- Optional Module: Migrating Legacy IaC
- Going Further: Fleet Management
- Cost
- Cleanup
- Troubleshooting
- Known Limitations
- Documentation and References
- Related Demo: Platform Engineering demo on Amazon EKS local clusters on AWS Outposts

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository holds the

### Getting started and usage: Getting Started

> The step-by-step walkthrough, with

### Limitations and security: Security and Hardening

> This environment is built

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,300,874 |
| Python | 1,300,804 |
| HCL | 83,174 |
| Shell | 75,210 |
| JavaScript | 14,315 |
| Dockerfile | 9,495 |
| CSS | 3,349 |
| HTML | 1,259 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- assets/backstage-genai/Dockerfile (capture: captured)
- extensions/idp-portal/package.json (capture: captured) — dependency clues: @cloudscape-design/board-components, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, jsdom, react, react-dom, react-router-dom, typescript, vite, vitest, yaml
- assets/backstage-genai/lock/package.json (capture: captured) — dependency clues: @backstage/cli, @backstage/cli-defaults, @backstage/e2e-test-utils, @jest/environment-jsdom-abstract, @playwright/test, @types/jest, jest, jsdom, node-gyp, prettier, typescript
- extensions/idp-portal/tests/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, jsonschema, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 3
- Last updated: 2026-11-22T23:13:48Z
- Last pushed: 2026-11-15T14:57:23Z
- Topics: amazon-eks, cnoe, eks-capabilities, kubernetes, platform-engineering

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-platform-engineering-foundations)
- [README](https://github.com/aws-samples/sample-platform-engineering-foundations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-platform-engineering-foundations/issues)
- [Releases](https://github.com/aws-samples/sample-platform-engineering-foundations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
