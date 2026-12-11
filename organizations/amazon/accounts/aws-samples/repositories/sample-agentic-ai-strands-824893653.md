# aws-samples/sample_agentic_ai_strands

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample_agentic_ai_strands](https://github.com/aws-samples/sample_agentic_ai_strands)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/sample_agentic_ai_strands/blob/master/README.md)
- README blob SHA: 5c11d8d9de24cd5f5a65f5ab18e1b8fdafc2cfeb
- README bytes captured: 10937
- README truncated at capture limit: False
- Repository ID: 824893653
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:53:14+00:00

### Short excerpt (up to 300 words)

> 本方案对应blog:亚马逊云科技中国区构建 Agentic AI 应用实践指南

### README headings

- Agentic AI with Strands Agents SDK [English](./README.en.md)
- 1.概述
- 1.1 功能特点
- 1.2 技术特色与优势
- 架构优势
- MCP集成优势
- Strands SDK优势
- 应用场景
- 1.3 系统架构图
- 1.4 系统流程图
- 2.安装方法（开发模式）
- 2.1. 依赖安装
- 2.1 NodeJS
- 2.2 Python
- 2.3 环境配置
- 2.4 环境变量设置
- for Development mode - ddb for user config
- 用户认证 - Amazon Cognito 用户池（必填，见2.4节；CDK部署会自动创建并设置）
- =============================================================================
- AWS Infra CONFIGURATION
- The default ECS platform is arm64, you can choose linux/amd64
- =============================================================================
- =============================================================================
- 如果在全球区，使用bedrock模型，需要如下Strands 配置
- AWS BEDROCK CONFIGURATION (for Bedrock provider, if not set, it will use same credential as AWS Infra)
- =============================================================================
- ============================
- 如果在中国区，使用openai兼容接口的模型，需要如下Strands 配置
- ============================
- ============================

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Agentic AI with Strands Agents SDK [English](./README.en.md)

> 本方案对应blog:亚马逊云科技中国区构建 Agentic AI 应用实践指南

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 236,877 |
| Python | 194,701 |
| Shell | 35,988 |
| JavaScript | 6,714 |
| CSS | 5,928 |
| Dockerfile | 1,569 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aiohttp, aws-sdk-bedrock-runtime, boto3, botocore, fastapi, mcp, openai, pandas, psycopg2-binary, pyjwt, python-dotenv, pytz, requests, rich, rx, smithy-aws-core, strands-agents, strands-agents-tools, tzdata, uvicorn
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- react_ui/Dockerfile (capture: captured)
- react_ui/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-secrets-manager, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-label, @radix-ui/react-popover, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-slot, @radix-ui/react-switch, @radix-ui/react-tabs, @radix-ui/react-toast, @tailwindcss/typography, @types/http-proxy, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, @types/uuid, autoprefixer

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 158
- Forks at capture: 31
- Last updated: 2026-10-07T10:39:55Z
- Last pushed: 2026-11-19T01:32:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample_agentic_ai_strands)
- [README](https://github.com/aws-samples/sample_agentic_ai_strands/blob/master/README.md)
- [Issues](https://github.com/aws-samples/sample_agentic_ai_strands/issues)
- [Releases](https://github.com/aws-samples/sample_agentic_ai_strands/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
