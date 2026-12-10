# aws-samples/sample-sketch-to-product-views

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sketch-to-product-views](https://github.com/aws-samples/sample-sketch-to-product-views)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sketch-to-product-views/blob/main/README.md)
- README blob SHA: 4be822b12cb652ca98f15b25b6cbdf28d5f12a03
- README bytes captured: 23333
- README truncated at capture limit: False
- Repository ID: 1449809889
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:37:37+00:00

### Short excerpt (up to 300 words)

> validate ─► analyse ─► Node.js 24 (the Lambda Every API route needs

### README headings

- Sketch to product views on AWS
- How it works
- Models
- Deploy to AWS
- Prerequisites
- Steps
- edit them: openai_api_key_secret_arn in dev.tfvars, the state bucket in dev.s3.tfbackend
- (litellm-gateway.example.tfvars is the variant for an image model behind a LiteLLM gateway)
- Using the web UI
- Configuration
- API
- Adapting it to your product and your image model
- Cost and data
- Layout
- Recommendations for production
- Docs
- Clean up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> validate ─► analyse ─►

### Technology and requirements: Prerequisites

> Node.js 24 (the Lambda

### Limitations and security: Security

> Every API route needs

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 882,251 |
| HCL | 106,039 |
| CSS | 36,093 |
| Shell | 5,806 |
| HTML | 3,731 |
| Makefile | 1,840 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: typescript
- api/package.json (capture: captured) — dependency clues: @aws-sdk/client-lambda, @sketch-to-product-views/contracts, @sketch-to-product-views/shared, @types/aws-lambda, @types/node, esbuild, tsx, typescript, zod
- cli/package.json (capture: captured) — dependency clues: @aws/durable-execution-sdk-js, @sketch-to-product-views/contracts, @sketch-to-product-views/pipeline, @sketch-to-product-views/shared, @types/node, sharp, tsx, typescript
- contracts/package.json (capture: captured) — dependency clues: tsx, typescript, zod
- pipeline/package.json (capture: captured) — dependency clues: @aws/durable-execution-sdk-js, @sketch-to-product-views/contracts, @sketch-to-product-views/shared, @types/node, esbuild, tsx, typescript, zod

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-12T14:34:30Z
- Last pushed: 2026-11-09T21:52:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sketch-to-product-views)
- [README](https://github.com/aws-samples/sample-sketch-to-product-views/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sketch-to-product-views/issues)
- [Releases](https://github.com/aws-samples/sample-sketch-to-product-views/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
