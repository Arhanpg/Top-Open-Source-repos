# aws-samples/generative-ai-demo-on-miro

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/generative-ai-demo-on-miro](https://github.com/aws-samples/generative-ai-demo-on-miro)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/generative-ai-demo-on-miro/blob/main/README.md)
- README blob SHA: 4d9fa1bb540c9119f49bf501d81c34242fe1890d
- README bytes captured: 11591
- README truncated at capture limit: False
- Repository ID: 665254547
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:40:01+00:00

### Short excerpt (up to 300 words)

> **Miro application** is running **This demo shows usecase **Miro application** is running 1. AWS account with

### README headings

- Getting Started
- Architecture overview
- Deployment
- Prerequisites
- To begin setup Generative AI demo in your AWS account, follow these steps:
- Start with creating Miro application
- 1. Familiarize yourself with Miro's Developer Platform:
- 2. Create [Miro Developer Team](https://developers.miro.com/docs/create-a-developer-team)
- 3. Go to the Miro App management Dashboard (**[https://miro.com/app/settings/user-profile/apps/](https://miro.com/app/settings/user-profile/apps/)**)
- 4. Copy client secret on app creation page
- Now everything ready to set up backend
- 5. Configure CLI access to AWS account via [profile](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-quickstart.html) or [environment variables](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html)
- 6. Bootstrap CDK stack in the target account:
- 7. Docker buildx is required to build Graviton2 Lambda images on x86 platform.
- 8. Configure Miro application client secret
- 9. Deploy backend
- 10. Return to Miro application creation dialog to complete app configuration
- 11. Add necessary permission.
- 12. Install the app to the team.
- Back to the Miro Developer Dashboard, click "More apps" icon on application bar, find your just installed app in the list and start working.
- Bedrock models
- Sagemaker endpoints (optional)
- Starting Sagemaker endpoints
- Demo extension with additional use-cases
- License
- Legal disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture overview

> **Miro application** is running

### Getting started and usage: Getting Started

> **This demo shows usecase

### Architecture and design: Architecture overview

> **Miro application** is running

### Technology and requirements: Prerequisites

> 1. AWS account with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 933,995 |
| TypeScript | 22,130 |
| Python | 11,723 |
| HTML | 1,655 |
| Shell | 412 |
| JavaScript | 305 |
| CSS | 235 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/aws-lambda, @types/jsonwebtoken, @types/node, esbuild, prettier
- frontend/package.json (capture: captured) — dependency clues: @mirohq/websdk-types, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, mirotone, react, react-dom, typescript, vite
- infrastructure/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @types/jest, @types/node, @types/prettier, @types/prompt, @types/prompts, aws-cdk, aws-cdk-lib, constructs, prompt, prompts, semver, source-map-support, ts-node, typescript
- functions/authorize/requirements.txt (capture: captured) — dependency clues: boto3, python-jose
- functions/mlInference/requirements.txt (capture: captured) — dependency clues: Pillow, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 40
- Forks at capture: 8
- Last updated: 2026-10-22T16:26:49Z
- Last pushed: 2025-01-23T09:05:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/generative-ai-demo-on-miro)
- [README](https://github.com/aws-samples/generative-ai-demo-on-miro/blob/main/README.md)
- [Issues](https://github.com/aws-samples/generative-ai-demo-on-miro/issues)
- [Releases](https://github.com/aws-samples/generative-ai-demo-on-miro/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
