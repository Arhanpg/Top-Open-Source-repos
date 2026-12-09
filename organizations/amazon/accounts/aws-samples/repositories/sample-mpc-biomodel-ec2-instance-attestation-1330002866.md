# aws-samples/sample-mpc-biomodel-ec2-instance-attestation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mpc-biomodel-ec2-instance-attestation](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation/blob/main/README.md)
- README blob SHA: de633ad736ae41e788e2bd4ce69f5afc06e080ad
- README bytes captured: 20547
- README truncated at capture limit: False
- Repository ID: 1330002866
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:48:03+00:00

### Short excerpt (up to 300 words)

> This project demonstrates how This sample performs one The UI is hosted An AWS account with **TPM access**: the service

### README headings

- Sample MPC Biomodel EC2 Instance Attestation
- Overview
- What this predicts (and what it does not)
- Architecture
- Features
- Project Structure
- Infrastructure Setup
- Deploy
- Option 1: everything in one stack
- Option 2: separate backend and frontend stacks
- Then build + roll the attested AMI (prod / Zero Operator Access by default) and deploy the UI:
- Post-deploy: create a test user
- Set a permanent password so there is no forced reset on first login:
- Backend CORS (handled automatically)
- Quick Start
- Prerequisites
- Dev/Test Environment (FOA profile)
- Point the build pipeline at the FOA profile, then deploy + let the pipeline build/roll.
- (cdk/lib/constructs/codebuild.ts -> BUILD_PROFILE = 'foa')
- Reach the running instance for debugging (no SSH keys needed):
- e.g. sudo journalctl -u boltz-backend -n 100
- The UI stays on Amplify; point its Backend Connection tab at this backend's URL.
- Building AMI with Kiwi (manual)
- API Endpoints
- Attestation Document
- Security Considerations
- Cleanup
- The artifacts are region-scoped, so point the CLI at the stack's region first:
- Why not a plain `cdk destroy`
- Handled automatically by the stack delete

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates how

### Features and capabilities: What this predicts (and what it does not)

> This sample performs one

### Architecture and design: Architecture

> The UI is hosted

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security Considerations

> **TPM access**: the service

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 541,052 |
| Python | 169,475 |
| Shell | 54,083 |
| CSS | 6,122 |
| JavaScript | 1,439 |
| HTML | 837 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app/requirements.txt (capture: captured) — dependency clues: aiofiles, biopython, boltz, boto3, cbor2, cryptography, einops, fastapi, httpx, numpy, prometheus-client, pyasn1, pycryptodome, pydantic, pytest, pytest-asyncio, python-dateutil, python-dotenv, pyyaml, starlette
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript
- app/frontend/package.json (capture: captured) — dependency clues: 3dmol, @aws-amplify/ui-react, @aws-sdk/client-auto-scaling, @aws-sdk/client-kms, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/client-ssm, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, aws-amplify, cbor-x, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, i18next, postcss

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-03T17:07:04Z
- Last pushed: 2026-11-12T00:40:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation)
- [README](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation/issues)
- [Releases](https://github.com/aws-samples/sample-mpc-biomodel-ec2-instance-attestation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
