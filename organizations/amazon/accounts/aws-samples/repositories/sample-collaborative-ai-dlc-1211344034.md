# aws-samples/sample-collaborative-ai-dlc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-collaborative-ai-dlc](https://github.com/aws-samples/sample-collaborative-ai-dlc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-collaborative-ai-dlc/blob/main/README.md)
- README blob SHA: 33a9ea7d037ab4a91b38b3e961734e941a9df5a0
- README bytes captured: 36812
- README truncated at capture limit: False
- Repository ID: 1211344034
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AI-DLC: Collaborative AI-Driven Development Lifecycle

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:21:13+00:00

### Short excerpt (up to 300 words)

> Collaborative AI-DLC is where The managed installer is Work is organized around See SECURITY.md for vulnerability

### README headings

- Watch Collaborative AI-DLC
- Why Collaborative AI-DLC
- Quickstart
- How it works
- Documentation
- Prerequisites
- Using an alternative container runtime
- Installation and operations
- Custom domain (optional)
- Bring your own certificate; manage DNS wherever you like.
- Or let Terraform request the certificate and create the records.
- Enterprise SSO (optional)
- Versions and updates
- Adopt an existing v1 deployment
- Destroy infrastructure
- Advanced manual deployment
- Set aws_region = "<aws-region>" in terraform/environments/dev.tfvars.
- For a custom domain, set app_domain plus either acm_certificate_arn or
- route53_zone_id in the same file; the commented block there explains both.
- Post-install configuration
- Agent credentials
- Provider OAuth apps
- Users and administrators
- Frontend deployment and local development
- Documentation site
- Testing and code quality
- Focused HTML matrix of one subsystem -> reports/dependency/focus.html
- Blast radius: every module that transitively depends on a file
- (escape the dots to match an exact file)
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Collaborative AI-DLC is where

### Getting started and usage: Quickstart

> The managed installer is

### Architecture and design: How it works

> Work is organized around

### Limitations and security: Security

> See SECURITY.md for vulnerability

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 15,202,975 |
| TypeScript | 6,708,354 |
| HCL | 1,163,131 |
| Shell | 135,762 |
| Python | 37,894 |
| Dockerfile | 12,973 |
| CSS | 11,786 |
| HTML | 1,434 |
| Cedar | 694 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @aws-sdk/client-sts, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @secretlint/secretlint-rule-preset-recommend, @smithy/config-resolver, @smithy/node-config-provider, @typescript-eslint/parser, @vitest/coverage-v8, aws-sdk-client-mock, aws-sdk-client-mock-vitest, dependency-cruiser, esbuild
- pyproject.toml (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @codemirror/commands, @codemirror/state, @codemirror/view, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-avatar, @radix-ui/react-collapsible, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-label, @radix-ui/react-popover, @radix-ui/react-progress, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-slot, @radix-ui/react-switch, @radix-ui/react-tabs, @radix-ui/react-toggle, @radix-ui/react-toggle-group
- lambda/agentcore/Dockerfile (capture: captured)
- lambda/agentcore/package.json (capture: captured) — dependency clues: @anthropic-ai/sandbox-runtime, @aws-lambda-powertools/logger, @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-bedrock, @aws-sdk/client-codecommit, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-ssm, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @modelcontextprotocol/sdk, @smithy/signature-v4, gremlin, gremlin-aws-sigv4, js-yaml, jsonc-parser, tar-stream, zod
- lambda/agents/package.json (capture: captured) — dependency clues: @anthropic-ai/sandbox-runtime, @aws-lambda-powertools/logger, @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-pricing, @aws-sdk/client-ssm, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @smithy/config-resolver, @smithy/node-config-provider, gremlin, gremlin-aws-sigv4

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 179
- Forks at capture: 72
- Last updated: 2026-12-06T06:21:08Z
- Last pushed: 2026-12-06T04:47:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-collaborative-ai-dlc)
- [README](https://github.com/aws-samples/sample-collaborative-ai-dlc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-collaborative-ai-dlc/issues)
- [Releases](https://github.com/aws-samples/sample-collaborative-ai-dlc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
