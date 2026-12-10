# aws-samples/sample-smart-home-assistant-agent-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-smart-home-assistant-agent-on-agentcore](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore/blob/main/README.md)
- README blob SHA: 1b7476557bd3dbb281e3bf64efb0c11662258962
- README bytes captured: 111113
- README truncated at capture limit: False
- Repository ID: 1201409749
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:42:01+00:00

### Short excerpt (up to 300 words)

> 面向"统一入口 Super App"管理员的运维视图，按监控大屏布局：顶部一条六信号状态条，下面三行成对面板。架构图默认折叠，打开页面即见运维数据。顶部可切换时间范围（24h / npm install -g @aws/agentcore Nine agents — one **Important:** In Bedrock Console See CONTRIBUTING for more

### README headings

- Smart Home Assistant Agent — Agent Harness 管理平台
- 设计理念（先读这一节）
- 前置条件
- 部署者 IAM 权限
- 快速开始
- 1. 配置 AWS 凭证
- 2. 安装 agentcore CLI（npm 全局包，deploy.sh 会校验版本 >= 0.13.0）
- 3. 设置 Python 环境
- 4. 一键部署
- 部署内容概览
- 使用指南
- 聊天机器人 —— 文字与语音双模式
- 管理控制台 —— Agent Harness Control Center
- Agent 运维统计大屏（Overview 页内）
- Skill ERP —— 用户自助发布技能
- A2A 专家 Agent（可选，演示用）
- 场景联动与定时自动化
- 音乐盛宴与观影盛宴（实时驱动）
- 发现能力：示例提示词库
- 面向开发者的四件事
- 性能与实测
- 添加管理员用户
- 生成测试数据（模拟真实用户）
- 本地开发
- 设备模拟器
- 聊天机器人
- 管理控制台
- Skill ERP
- Strands Agent
- 配置与自定义

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Agent 运维统计大屏（Overview 页内）

> 面向"统一入口 Super App"管理员的运维视图，按监控大屏布局：顶部一条六信号状态条，下面三行成对面板。架构图默认折叠，打开页面即见运维数据。顶部可切换时间范围（24h /

### Getting started and usage: 2. Install the agentcore CLI (global npm package; deploy.sh checks for >= 0.13.0)

> npm install -g @aws/agentcore

### Architecture and design: Design principles (read this first)

> Nine agents — one

### Technology and requirements: Prerequisites

> **Important:** In Bedrock Console

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,663,006 |
| TypeScript | 1,138,032 |
| CSS | 74,447 |
| Shell | 32,901 |
| JavaScript | 6,407 |
| HTML | 1,940 |
| Dockerfile | 222 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- admin-console/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/credential-providers, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/react, @types/react-dom, amazon-cognito-identity-js, css-loader, html-webpack-plugin, jwt-decode, react, react-dom, style-loader, ts-loader, typescript, webpack, webpack-cli, webpack-dev-server
- agent/Dockerfile (capture: captured)
- agent/pyproject.toml (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, aws_sdk_bedrock_runtime, bedrock-agentcore, boto3, browser-use, httpx, mcp, opentelemetry-exporter-otlp-proto-http, playwright, requests, strands-agents, strands-agents-tools, websockets
- agent/requirements.txt (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, aws_sdk_bedrock_runtime, bedrock-agentcore, boto3, browser-use, httpx, mcp, opentelemetry-exporter-otlp-proto-http, playwright, requests, strands-agents, strands-agents-tools, websockets
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- chatbot/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-browser, @aws-sdk/client-bedrock-agentcore, @aws-sdk/credential-providers, @aws-sdk/protocol-http, @aws-sdk/signature-v4, @aws-sdk/util-format-url, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/react, @types/react-dom, @types/uuid, amazon-cognito-identity-js, copy-webpack-plugin, css-loader, html-webpack-plugin, jwt-decode, react, react-dom, react-markdown

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 0
- Last updated: 2026-10-02T01:42:59Z
- Last pushed: 2026-10-02T01:42:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore)
- [README](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-smart-home-assistant-agent-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
