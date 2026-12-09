# aws-samples/sample-long-running-app-harness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-long-running-app-harness](https://github.com/aws-samples/sample-long-running-app-harness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-long-running-app-harness/blob/main/README.md)
- README blob SHA: bcfd578ca61412d706deb0997dd030d5be812bab
- README bytes captured: 16657
- README truncated at capture limit: False
- Repository ID: 1213876276
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:00:04+00:00

### Short excerpt (up to 300 words)

> flowchart LR User([Developer]) -->|opens AWS account with Bedrock

### README headings

- Sample Long Running App Harness
- Architecture
- Quick Start
- Prerequisites
- Deployment Steps
- 0. Copy and fill in your local config
- Edit Makefile.local: set AWS_PROFILE, AWS_REGION, VPC_ID, GITHUB_REPO
- 1. Register the GitHub Actions OIDC provider in your AWS account (one-time)
- 2. Deploy CDK infrastructure (ECR, S3 buckets, CloudFront, IAM roles)
- Roles trust GitHub Actions from GITHUB_REPO via OIDC — no IAM user / access keys.
- 3. Build and push the Docker image (ECR URI from: make show-config)
- 4. Create the AgentCore runtime (first time only)
- Copy the agentRuntimeId from the output into Makefile.local as AGENT_RUNTIME_ID
- Then update the runtime environment:
- 5. Populate repo variables in GitHub (prints the gh commands for you)
- GitHub Setup
- AWS Secrets Manager
- How It Works
- Creating a New Project
- 1. Create a build plan directory
- 2. Write BUILD_PLAN.md
- 3. Launch with your project name
- Via make
- Or override just the variable
- What PROJECT_NAME controls
- Working with Existing Projects (Experimental)
- Setup (Interactive)
- Setup (Manual)
- In your target repo:
- Edit .harness/PROJECT_HARNESS.md with your project's build/test/verify details

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart LR User([Developer]) -->|opens

### Technology and requirements: Prerequisites

> AWS account with Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 845,515 |
| Python | 329,002 |
| Makefile | 24,349 |
| CSS | 20,125 |
| JavaScript | 19,342 |
| Dockerfile | 3,017 |
| Shell | 1,431 |
| HTML | 1,099 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @playwright/test, @types/node, typescript
- requirements.txt (capture: captured) — dependency clues: PyGithub, aiofiles, aws-opentelemetry-distro, boto3, claude-agent-sdk, diagrams, opentelemetry-api, python-dotenv
- frontend-scaffold-template/package.json (capture: captured) — dependency clues: @dnd-kit/core, @dnd-kit/sortable, @dnd-kit/utilities, @eslint/js, @hookform/resolvers, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-aspect-ratio, @radix-ui/react-avatar, @radix-ui/react-checkbox, @radix-ui/react-collapsible, @radix-ui/react-context-menu, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-hover-card, @radix-ui/react-label, @radix-ui/react-menubar, @radix-ui/react-navigation-menu, @radix-ui/react-popover, @radix-ui/react-progress
- generated-app/package.json (capture: captured) — dependency clues: @playwright/test, playwright

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 8
- Forks at capture: 1
- Last updated: 2026-09-01T18:28:16Z
- Last pushed: 2026-10-18T09:11:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-long-running-app-harness)
- [README](https://github.com/aws-samples/sample-long-running-app-harness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-long-running-app-harness/issues)
- [Releases](https://github.com/aws-samples/sample-long-running-app-harness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
