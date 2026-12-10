# aws-samples/sample-pricing-assistant-for-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pricing-assistant-for-aws](https://github.com/aws-samples/sample-pricing-assistant-for-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pricing-assistant-for-aws/blob/main/README.md)
- README blob SHA: 58342aec887dfdd574f98b729e4bb0e4a4300973
- README bytes captured: 23209
- README truncated at capture limit: False
- Repository ID: 1242685609
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Conversational AWS cost estimator. Sample reference architecture using Amazon Bedrock + Claude with the AWS Pricing API and Savings Plans API for live, tool-using cost estimates. Frontend on ECS Fargate, CloudFront + WAF, optional Cognito auth, GitOps CodePipeline.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:26:14+00:00

### Short excerpt (up to 300 words)

> 🌙 **Dark/Light Theme**: Responsive brew install --cask drawio Node.js 20+ and npm File size limits (10MB)

### README headings

- AWS Pricing Assistant
- ⚠️ Disclaimer
- 🚀 Features
- 🏗️ Architecture
- GitOps CI/CD Pipeline Architecture
- Regenerating diagrams
- 1. Install draw.io desktop (one time, for PNG export)
- 2. Run the skill via headless Claude Code, Kiro CLI, or Amazon Q with the plugin loaded
- (see https://builder.aws.com/content/3Dd4PzYvNS7knkGhX5qNvtkcbkf for the migration write-up)
- Prompt: "Use the aws-architecture-diagram skill in analyze mode to generate
- docs/aws-pricing-assistant-architecture.drawio and
- docs/cicd-pipeline-architecture.drawio"
- 3. Export PNG previews
- Current AWS Infrastructure:
- 🛠️ Setup Instructions
- Prerequisites
- 🚀 AWS Production Setup (Fresh Account)
- Step 1: Clone Repository
- Step 2: Deploy Infrastructure Stacks
- Set your preferred AWS region
- 1. VPC and Networking
- 2. ECS Cluster and ALB (wait for VPC to complete)
- 3. Bedrock Guardrails (wait for ECS to complete)
- 5. ECS Services (wait for Guardrails to complete)
- 6. Monitoring Dashboard and Alerts (wait for Services to complete)
- 7. CloudFront CDN and ALB Listeners (wait for Monitoring to complete)
- 8. us-east-1 Prerequisites (cross-region artifact bucket for pipeline)
- 9. WAF Rate Limiting (must be us-east-1 for CloudFront scope)
- 10. CI/CD Pipeline (wait for all above to complete)
- Step 3: Create ACM Certificates

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: 🚀 Features

> 🌙 **Dark/Light Theme**: Responsive

### Getting started and usage: 1. Install draw.io desktop (one time, for PNG export)

> brew install --cask drawio

### Technology and requirements: Prerequisites

> Node.js 20+ and npm

### Limitations and security: 🔒 Security Features

> File size limits (10MB)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 346,492 |
| Shell | 6,422 |
| JavaScript | 5,864 |
| CSS | 4,986 |
| HTML | 3,546 |
| Dockerfile | 2,138 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: concurrently, ws
- backend/Dockerfile (capture: captured)
- backend/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-pricing, @aws-sdk/client-s3, @aws-sdk/client-savingsplans, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @cdktf/hcl2json, @types/cors, @types/express, @types/js-yaml, @types/morgan, @types/multer, @types/node, @types/ws, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, axios
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @tailwindcss/forms, @tailwindcss/typography, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, aws-amplify, axios, clsx, date-fns, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, lucide-react, postcss, react, react-dom, react-markdown

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-28T11:42:49Z
- Last pushed: 2026-12-05T00:50:34Z
- Topics: amazon-bedrock, aws, aws-pricing, aws-samples, claude, cloudformation, cloudfront, codepipeline, cost-estimation, ecs-fargate, finops, generative-ai, gitops, llm, sample

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pricing-assistant-for-aws)
- [README](https://github.com/aws-samples/sample-pricing-assistant-for-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pricing-assistant-for-aws/issues)
- [Releases](https://github.com/aws-samples/sample-pricing-assistant-for-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
