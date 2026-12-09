# aws-samples/sample-customer-support-agent-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-customer-support-agent-on-agentcore](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore/blob/main/README.md)
- README blob SHA: d40ecd9385e2f55f04a9bb2ee0e08a5e9ea84ee4
- README bytes captured: 21008
- README truncated at capture limit: False
- Repository ID: 1185044314
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:50:24+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Customer Service Agent
- 项目结构
- 功能特性
- 支持的操作
- 敏感场景处理
- 前置条件
- 部署指南 (从零开始)
- Step 1: 安装依赖
- 或
- Step 2: 配置 AWS Credentials
- 方式1: 环境变量
- 方式2: AWS CLI
- Step 3: 创建基础设施 (DynamoDB + Bedrock KB)
- Step 4: 创建 AgentCore Memory
- Step 5: 本地运行
- 默认用户
- 指定用户 ID
- 禁用 Skills
- 禁用记忆
- Step 6: 部署到 AgentCore Runtime (生产)
- 6a. 替换配置占位符
- 快速查找所有占位符
- 6b. 使用 AgentCore Starter Toolkit 部署
- 安装 Starter Toolkit
- 初始化项目配置 (生成 .bedrock_agentcore.yaml)
- 启动部署 (自动构建 Docker 镜像、推送 ECR、创建/更新 Runtime)
- 6c. 添加 IAM 权限
- DynamoDB + Bedrock KB 访问权限
- AgentCore Memory 访问权限 (如果启用了 Memory)
- 6d. 更新部署 (后续迭代)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 255,502 |
| Shell | 32,966 |
| Lua | 2,586 |
| Dockerfile | 2,100 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, claude-agent-sdk, fakeredis, httpx, langsmith, opentelemetry-api, opentelemetry-sdk, pytest, pytest-asyncio, python-dotenv, redis
- requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, aws-requests-auth, bedrock-agentcore, boto3, claude-agent-sdk, fastapi, httpx, mcp, opentelemetry-api, opentelemetry-exporter-otlp-proto-http, opentelemetry-sdk, pydantic, python-dotenv, redis, requests, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-07-06T06:05:38Z
- Last pushed: 2026-03-24T12:09:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore)
- [README](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-customer-support-agent-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
