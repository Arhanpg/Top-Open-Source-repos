# aws-samples/sample-aws-devops-agent-slack-bridge

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-devops-agent-slack-bridge](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge/blob/main/README.md)
- README blob SHA: cc87f870621aa7662046c929502733bc22e20713
- README bytes captured: 35325
- README truncated at capture limit: False
- Repository ID: 1253255010
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:36:23+00:00

### Short excerpt (up to 300 words)

> git clone <repo-url> &&

### README headings

- AWS DevOps Agent ↔ Slack Bridge
- 它是什么
- 主要特性
- Quick Start
- edit .env with your account/region/Slack/Agent Space values
- 0.0 为什么要做这个 bridge
- 0. 架构总览
- 2. 前置条件
- 2.1 账号侧
- 2.2 boto3 版本（重要）
- 2.3 Slack 集成（已就绪）
- 2.4 本机工具
- 2.5 Configuration (`.env`)
- 3. 部署
- 3.1 准备 .env
- 编辑 .env 填真值后再继续。详见 §2.5 Configuration。
- 3.2 一键部署核心组件
- 3.3 加靠谱的告警（针对 EKS node 故障）
- 4. 文件结构
- 5. 核心代码（关键改动点）
- 5.0 Chat CLI（交互式实时对话）
- 单轮问答
- 交互式 REPL（多轮上下文）
- 恢复之前的会话（多轮追问）
- 看到 executionId / token usage / tool calls / context utilization
- 看到 Agent 的 thinking 过程
- 5.1 Lambda-A：通用化的 description（含 bug fix）
- 把所有 dimensions 都摊出来，不假设是 EC2
- ⚠️ accountId / region 在 EventBridge event 的 TOP LEVEL，不在 detail 里！
- 之前曾从 detail.get("accountId") 读，永远是空。现在从 event.get("account") 读。

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> git clone <repo-url> &&

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 118,417 |
| Shell | 56,420 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-07-02T13:24:05Z
- Last pushed: 2026-05-29T09:37:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge)
- [README](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge/issues)
- [Releases](https://github.com/aws-samples/sample-aws-devops-agent-slack-bridge/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
