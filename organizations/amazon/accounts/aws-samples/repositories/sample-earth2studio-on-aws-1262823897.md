# aws-samples/sample-earth2studio-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-earth2studio-on-aws](https://github.com/aws-samples/sample-earth2studio-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-earth2studio-on-aws/blob/main/README.md)
- README blob SHA: 03af63543f358b2fa9bf4c949c68c8014dfd3839
- README bytes captured: 37364
- README truncated at capture limit: False
- Repository ID: 1262823897
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS CDK reference architecture serving NVIDIA Earth2Studio's DLWP and FourCastNet v3 weather models on Amazon SageMaker async endpoints, behind a Cognito-secured React SPA on CloudFront with AWS WAF protection. End-to-end deploy in under an hour.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:42:01+00:00

### Short excerpt (up to 300 words)

> The following diagram shows git clone https://github.com/aws-samples/sample-earth2studio-on-aws.git cd You need the following All infrastructure passes the

### README headings

- Run your own global AI weather forecast on AWS with NVIDIA Earth2Studio, Amazon SageMaker, and AWS CDK
- Solution overview
- Table of contents
- What you’ll build
- Costs and performance
- Prerequisites
- Getting an NGC API key
- Walkthrough
- Step 1 — Configure AWS credentials and region
- aws_session_token = ...   # only for temporary creds (SSO, STS, Isengard, etc.)
- Step 2 — Clone the repository and install dependencies
- Python virtualenv for CDK
- Dependencies for the SageMaker deploy/invoke scripts used in Steps 9–10
- (boto3, sagemaker, numpy, xarray)
- Node.js dependencies for the React frontend.
- The first `npm run build` is required because the CDK app references
- `frontend/dist/` as a deployment asset; every `cdk` command (bootstrap,
- synth, diff, deploy) fails at app-load time if that directory does not
- exist. Step 6 rebuilds it later with the real Cognito IDs.
- Step 3 — Run `setup.sh`
- A. Interactive — script prompts for the NGC key (recommended for first-time setup)
- B. Non-interactive — supply the key via env var (CI / repeat setups)
- C. Credentials check only — does NOT write anything to Secrets Manager
- Step 4 — Bootstrap AWS CDK
- → CREATE_COMPLETE  or  UPDATE_COMPLETE
- Step 5 — Deploy the SageMaker infrastructure stack
- Step 6 — Build and deploy the frontend
- Leave the placeholders for now — we'll fix them in Pass 2.
- Edit frontend/.env.local with the values from above:
- VITE_DEV_MODE=false

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The following diagram shows

### Getting started and usage: Step 2 — Clone the repository and install dependencies

> git clone https://github.com/aws-samples/sample-earth2studio-on-aws.git cd

### Technology and requirements: Prerequisites

> You need the following

### Limitations and security: Security

> All infrastructure passes the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 210,077 |
| TypeScript | 82,217 |
| Shell | 15,926 |
| Dockerfile | 10,951 |
| CSS | 630 |
| JavaScript | 614 |
| HTML | 601 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @types/react-plotly.js, @vitejs/plugin-react, amazon-cognito-identity-js, autoprefixer, plotly.js, postcss, react, react-dom, react-globe.gl, react-plotly.js, tailwindcss, three, typescript, vite
- sagemaker_deploy/requirements.txt (capture: captured) — dependency clues: boto3, numpy, sagemaker, xarray
- sagemaker_deploy/container_fcn3/Dockerfile (capture: captured)
- sagemaker_deploy/container_fcn3_dlc/Dockerfile (capture: captured)
- sagemaker_deploy/model_code_dlwp/requirements.txt (capture: captured) — dependency clues: earth2studio, netCDF4, nvidia-physicsnemo, warp-lang, xarray, zarr

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-09-01T14:40:41Z
- Last pushed: 2026-10-19T11:17:58Z
- Topics: aws, dlwp, nvidia-earth2, physics-model, sagemaker, weather-forecast

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-earth2studio-on-aws)
- [README](https://github.com/aws-samples/sample-earth2studio-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-earth2studio-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-earth2studio-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
