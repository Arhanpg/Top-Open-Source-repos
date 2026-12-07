# aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch/blob/main/README.md)
- README blob SHA: 5f6c29fbd7c2f4011d93590dd7da0345f46a5bb1
- README bytes captured: 13723
- README truncated at capture limit: False
- Repository ID: 1469697989
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:11:57+00:00

### Short excerpt (up to 300 words)

> 本 PoC 验证一件事：能否用 AgentCore Gateway 的 interceptor（Lambda）按 query 语言把同一个搜索工具调用分流到不同的搜索服务。 英文 query 走 **AgentCore Web Search** 中文 query 走 **AnySearch**（默认）或 **博查（Bocha）**，部署时用 --cn-provider 选择 Agent 只看到一个工具 websearch___WebSearch，看不到也调用不到第三方搜索工具，两边返回的结果格式完全一致。

### README headings

- AgentCore Gateway 拦截器按语言路由搜索 PoC
- 免责声明
- 第三方服务
- 搜索结果是不可信输入
- 结论
- 架构
- 文件说明
- 运行步骤
- 1. 准备环境
- 2. 保存第三方搜索的 API key
- 3. 部署
- 4. 测试
- 实现要点
- 语言判断
- 参数映射
- 凭证注入
- 统一返回格式
- 权限
- 实测发现
- 局限
- 端到端示例：AgentCore Managed Harness
- 清理
- 安全
- 许可证

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: AgentCore Gateway 拦截器按语言路由搜索 PoC

> 本 PoC 验证一件事：能否用 AgentCore Gateway 的 interceptor（Lambda）按 query 语言把同一个搜索工具调用分流到不同的搜索服务。 英文 query 走 **AgentCore Web Search** 中文 query 走 **AnySearch**（默认）或 **博查（Bocha）**，部署时用 --cn-provider 选择 Agent 只看到一个工具 websearch___WebSearch，看不到也调用不到第三方搜索工具，两边返回的结果格式完全一致。

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 39,935 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, botocore, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-24T05:51:56Z
- Last pushed: 2026-11-24T05:51:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch)
- [README](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-gateway-Websearch-hybird-with-3p-Chinese-Websearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
