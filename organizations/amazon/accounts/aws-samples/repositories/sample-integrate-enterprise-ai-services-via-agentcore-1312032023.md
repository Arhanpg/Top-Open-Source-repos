# aws-samples/sample-integrate-enterprise-ai-services-via-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-integrate-enterprise-ai-services-via-agentcore](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore/blob/main/README.md)
- README blob SHA: 7b6d043534736f048a4cf0252cdf4647564ca189
- README bytes captured: 11879
- README truncated at capture limit: False
- Repository ID: 1312032023
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:57:16+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- 通过 Amazon Bedrock AgentCore Gateway 接入企业自建 AI 服务
- 架构
- 四个示例服务
- 前置条件
- 快速开始
- 1. 创建 Python 环境
- 2. 从模板复制配置并编辑(默认区域 ap-northeast-1)
- config.env 已被 git 忽略;config.example.env 是提交进仓库的模板。
- 3. 一键部署(EKS 预置约 15-25 分钟)
- 4. 校验网关连通性与工具发现
- 5. 销毁全部资源
- TLS 由 API Gateway 自动提供
- 配置
- 目录结构
- 部署流程
- 费用提示
- 安全
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 108,319 |
| Shell | 19,142 |
| Dockerfile | 2,495 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- gateway/requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, httpx
- infrastructure/cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.lambda-layer-kubectl-v31, constructs
- services/claude-agent/Dockerfile (capture: captured)
- services/claude-agent/requirements.txt (capture: captured) — dependency clues: claude-agent-sdk, fastapi, httpx, mcp, pydantic, python-jose, uvicorn
- services/langgraph-agent/Dockerfile (capture: captured)
- services/langgraph-agent/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, langchain-aws, langchain-core, langgraph, pydantic, python-jose, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-26T02:38:48Z
- Last pushed: 2026-11-02T22:56:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore)
- [README](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-integrate-enterprise-ai-services-via-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
