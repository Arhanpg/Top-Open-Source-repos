# aws-samples/cloudfront-secure-media

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cloudfront-secure-media](https://github.com/aws-samples/cloudfront-secure-media)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cloudfront-secure-media/blob/main/README.md)
- README blob SHA: 0c23434373d997e5cdd7fd63d48eed91d80f8035
- README bytes captured: 5264
- README truncated at capture limit: False
- Repository ID: 330786513
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Referece code for protecting your Amazon CloudFront media distributions with AWS Cognito JWT Token, Lambda@Edge and Video.js

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:28:34+00:00

### Short excerpt (up to 300 words)

> See **docs/ARCHITECTURE.md** for the AWS credentials configured for

### README headings

- 🔐 Secure Media Streaming on CloudFront
- 🏗️ Architecture
- 📁 Repository Layout
- 🔀 Which edge-auth mode? (read before deploying)
- 🚀 Deploy
- Prerequisites
- 1. Deploy the foundation (infrastructure)
- or:
- 2. Run the frontend
- 3. Test
- 🔁 Switching modes
- 🎥 Optional: use your own video
- Place a source file at foundation/assets/demo/source/, then:
- 🧹 Cleanup *(optional)*
- 📄 License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: 🏗️ Architecture

> See **docs/ARCHITECTURE.md** for the

### Technology and requirements: Prerequisites

> AWS credentials configured for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 67,756 |
| TypeScript | 17,981 |
| CSS | 17,184 |
| HTML | 1,678 |
| Shell | 1,325 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- foundation/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @vitejs/plugin-react, aws-amplify, react, react-dom, vite
- tests/package.json (capture: captured)
- foundation/lambda/kvs-populate/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudfront-keyvaluestore, @aws-sdk/client-secrets-manager, @aws-sdk/signature-v4a
- foundation/edge/lambda-edge/jwt-auth/package.json (capture: captured) — dependency clues: @aws-sdk/client-ssm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 24
- Forks at capture: 10
- Last updated: 2026-08-05T14:47:58Z
- Last pushed: 2026-11-12T00:51:01Z
- Topics: amplify, aws, aws-amplify, aws-lambda, cloudfront, jwt-token, media, react, serverless, video, videojs

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cloudfront-secure-media)
- [README](https://github.com/aws-samples/cloudfront-secure-media/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cloudfront-secure-media/issues)
- [Releases](https://github.com/aws-samples/cloudfront-secure-media/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
