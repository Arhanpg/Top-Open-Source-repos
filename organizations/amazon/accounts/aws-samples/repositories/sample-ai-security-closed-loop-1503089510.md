# aws-samples/sample-ai-security-closed-loop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-security-closed-loop](https://github.com/aws-samples/sample-ai-security-closed-loop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-security-closed-loop/blob/main/README.md)
- README blob SHA: 96a67cffc1a70ccb69d4abb8f6e4bc4e5e130263
- README bytes captured: 42744
- README truncated at capture limit: False
- Repository ID: 1503089510
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample AI-driven security closed loop on AWS: collects identity and CloudTrail findings into Security Hub, labels them high/medium/low, sends SES alerts, remediates with SSM Automation (auto or after approval), re-verifies and closes, with an S3 audit trail. Optional AWS Organizations mode and DevOps Agent investigations.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T19:05:37+00:00

### Short excerpt (up to 300 words)

> AWS 上的 AI 驱动安全闭环（SecLoop）：身份与访问管理的安全发现统一汇聚到

### README headings

- ai-security-closed-loop
- 目录
- 简介
- 看板与控制台
- 部署指南
- 第 1 步：准备
- 第 2 步：部署主栈 `deploy/deploy.sh`
- 第 3 步：部署控制台 `deploy/deploy-console.sh`
- 第 4 步：创建用户并登录
- 第 5 步（可选）：开启组织管理
- 验证与日常操作
- 目录结构
- GuardDuty 集成
- 公网暴露（安全组 0.0.0.0/0）
- 当月费用
- 告警与处置流程
- 附录
- 信号来源
- CloudTrail 检测规则
- 标签规则（全部）
- Runbook
- 处置剧本（默认）
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: ai-security-closed-loop

> AWS 上的 AI 驱动安全闭环（SecLoop）：身份与访问管理的安全发现统一汇聚到

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 407,827 |
| JavaScript | 160,113 |
| Shell | 40,161 |
| HTML | 537 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- web/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @vitejs/plugin-react, react, react-dom, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-22T05:57:57Z
- Last pushed: 2026-12-26T14:32:34Z
- Topics: aws, aws-organizations, aws-security-hub, cloudformation, cloudtrail, iam, incident-response, security-automation, ssm-automation, step-functions

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-security-closed-loop)
- [README](https://github.com/aws-samples/sample-ai-security-closed-loop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-security-closed-loop/issues)
- [Releases](https://github.com/aws-samples/sample-ai-security-closed-loop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
