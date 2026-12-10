# aws-samples/sample-s3-semantic-search

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-semantic-search](https://github.com/aws-samples/sample-s3-semantic-search)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-semantic-search/blob/main/README.md)
- README blob SHA: 4e33e2cb8188e5680a6c105483a2ea9745c4974e
- README bytes captured: 12746
- README truncated at capture limit: False
- Repository ID: 1276883645
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless photo sharing app with AI-powered semantic search using Amazon S3 Vectors and Bedrock Nova Multimodal Embeddings. Built with .NET 10, presigned S3 uploads, and event-driven processing on AWS Lambda.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:34:49+00:00

### Short excerpt (up to 300 words)

> cd frontend && npm graph TD USER((User)) --> .NET 10 SDK AWS **No authentication** — Open

### README headings

- SnapFind — Serverless Photo Sharing with AI-Powered Semantic Search
- Demo
- Upload images
- Semantic Search
- Architecture
- How It Works
- Tech Stack
- Prerequisites
- Project Structure
- Local Development
- Install frontend dependencies and build CSS (first time only)
- Run the app
- Deployment
- Bootstrap CDK (first time only)
- Build both Lambdas
- Deploy all CDK stacks (CORS is automatically configured using the CloudFront domain)
- Install frontend dependencies, build CSS, and update config.js with the API URL from CDK output
- Edit frontend/config.js — replace the apiBaseUrl with your API Gateway URL
- Sync frontend to S3
- API Endpoints
- Cost
- FAQ: Understanding Search Relevance
- Q: Why does the tiger image have a low relevance score (25%) when it's an exact match?
- Q: Why does the parrot rank higher (17.8%) than the cheetah (16.5%)?
- Q: Why does image-to-image search return better results than text search?
- Q: Why is the upload limit 25 MB when S3 supports 5 GB?
- Q: Why doesn't duplicate upload create duplicate vectors?
- Limitations
- Production Recommendations
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install frontend dependencies and build CSS (first time only)

> cd frontend && npm

### Architecture and design: Architecture

> graph TD USER((User)) -->

### Technology and requirements: Prerequisites

> .NET 10 SDK AWS

### Limitations and security: Limitations

> **No authentication** — Open

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 114,290 |
| HTML | 36,542 |
| JavaScript | 1,077 |
| CSS | 23 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @tailwindcss/cli, serve, tailwindcss
- infra/PhotoSharingApp.Infra.csproj (capture: captured)
- src/PhotoSharingApp.Api/PhotoSharingApp.Api.csproj (capture: captured)
- src/PhotoSharingApp.AppHost/PhotoSharingApp.AppHost.csproj (capture: captured)
- src/PhotoSharingApp.Processing/PhotoSharingApp.Processing.csproj (capture: captured)
- src/PhotoSharingApp.ServiceDefaults/PhotoSharingApp.ServiceDefaults.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-08T09:59:58Z
- Last pushed: 2026-10-18T14:07:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-semantic-search)
- [README](https://github.com/aws-samples/sample-s3-semantic-search/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-semantic-search/issues)
- [Releases](https://github.com/aws-samples/sample-s3-semantic-search/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
