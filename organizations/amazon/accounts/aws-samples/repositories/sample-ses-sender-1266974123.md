# aws-samples/sample-ses-sender

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ses-sender](https://github.com/aws-samples/sample-ses-sender)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ses-sender/blob/main/README.md)
- README blob SHA: a5e973faa2f32d1a9aa045a8d0f76c631a78e290
- README bytes captured: 30715
- README truncated at capture limit: False
- Repository ID: 1266974123
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:32:00+00:00

### Short excerpt (up to 300 words)

> 基于 AWS SES 的邮件批量发送管理平台，前后端分离架构，支持多用户、权限管理、客群管理、批量发送和送达率追踪。

### README headings

- SES Sender
- 界面预览
- 功能概览
- 管理员
- 普通用户
- 技术栈
- 项目结构
- 快速开始
- 1. 环境准备
- 2. 配置
- AWS 区域
- SES Configuration Set（用于 VDM 追踪送达率/打开率，留空则不追踪）
- AWS SES 账户级抑制名单自动同步（只读，每 300 秒）
- SQS 队列 URL（用于每封邮件的事件追踪，留空则不追踪）
- 退订链接基础 URL（公网可访问的后端地址，留空则不添加退订链接）
- AI 模版优化（AWS Bedrock，留空则禁用 AI 功能）
- MySQL 配置
- 3. 启动
- 4. 访问
- 5. 默认管理员
- AWS CDK 部署（生产环境）
- 部署后创建的资源
- 前置要求
- 部署
- 首次在该账号/区域使用 CDK 需先 bootstrap（只需一次）
- 一键部署（自动构建镜像 + 创建全部资源）
- 常用参数
- 指定区域 / 账户
- VPC 配额已满时复用已有 VPC
- 高可用：多 AZ NAT

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: SES Sender

> 基于 AWS SES 的邮件批量发送管理平台，前后端分离架构，支持多用户、权限管理、客群管理、批量发送和送达率追踪。

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 442,947 |
| TypeScript | 363,442 |
| JavaScript | 45,820 |
| Shell | 6,761 |
| CSS | 1,922 |
| Mako | 704 |
| Dockerfile | 498 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: alembic, bcrypt, boto3, cryptography, defusedxml, fastapi, openpyxl, passlib, pydantic, pymysql, pytest, pytest-mock, python-dotenv, python-jose, python-multipart, redis, sqlalchemy, uvicorn
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @tailwindcss/postcss, @types/node, @types/react, @types/react-dom, dompurify, eslint, eslint-config-next, next, react, react-dom, tailwindcss, typescript
- mcp-server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-10-31T04:04:43Z
- Last pushed: 2026-10-31T11:51:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ses-sender)
- [README](https://github.com/aws-samples/sample-ses-sender/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ses-sender/issues)
- [Releases](https://github.com/aws-samples/sample-ses-sender/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
