# aws-samples/sample-agentcore-runtime-interactive-shell-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-runtime-interactive-shell-demo](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo/blob/main/README.md)
- README blob SHA: 20f9f8c9e171260f7dc0648a03b30e4aca68e185
- README bytes captured: 12910
- README truncated at capture limit: False
- Repository ID: 1265338633
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:28:46+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- AgentCore Runtime — 交互式 Shell 演示
- 1. 新旧 API 对比
- 2. 部署信息
- 3. 演示索引
- 4. 在 macOS 上运行演示
- 4.0 前置检查
- 必备文件
- 包含 AgentCore SDK 的 Python venv
- AgentCore CLI
- AWS 凭证
- 4.1 Demo 1 — 会话状态对比（约 30 秒，全自动）
- 4.2 Demo 5 — 并发上限（约 15 秒，全自动）
- 4.3 Demo 3 — 重连与回放（约 25 秒，全自动）
- 4.4 Demo 4 — 调试与环境检查（半交互）
- 跳过末尾的交互 shell：
- 4.5 Demo 2 — 全屏 TUI（交互式，需真终端）
- 按 Enter 进入容器 shell。
- 1. 没有 TTY 时 htop 拒绝启动。
- 预期：Error opening terminal: unknown.
- 2. less 在非 TTY 上降级为类 cat 行为。
- 预期：直接打印文件内容，无翻页 UI。
- 3. vim 拒绝进入交互模式。
- 预期：Vim: Warning: Output is not to a terminal。
- 4.6 Demo 6 — Kiro CLI on AgentCore（交互式，需 Kiro 账号）
- 容器无图形浏览器，需要显式选择 device flow；不加 --use-device-flow 会
- 报 "Failed to open browser ... No such file or directory"。
- CLI 打印一段 URL 与一次性 code。在本机浏览器打开该 URL，输入 code 完成
- SSO，CLI 自动检测登录完成。
- 4.7 演示过程中常用辅助命令
- 查看 runtime 状态（agentcore CLI 子命令需要在项目目录中运行）

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 26,785 |
| Python | 9,832 |
| JavaScript | 5,009 |
| Shell | 3,495 |
| Dockerfile | 2,704 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- AcShellDemo/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- AcShellDemo/app/AcShellDemo/Dockerfile (capture: captured)
- AcShellDemo/app/AcShellDemo/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, mcp, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-26T09:05:52Z
- Last pushed: 2026-09-11T01:36:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo)
- [README](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-runtime-interactive-shell-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
