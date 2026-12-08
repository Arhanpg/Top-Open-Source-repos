# aws-samples/sample-aws-self-hosted-sandbox

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-self-hosted-sandbox](https://github.com/aws-samples/sample-aws-self-hosted-sandbox)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-self-hosted-sandbox/blob/main/README.md)
- README blob SHA: 12b7d5338f483e169ab7efa8bb017af82963716a
- README bytes captured: 48522
- README truncated at capture limit: False
- Repository ID: 1271762224
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

a production-grade AI Agent sandbox platform built on AWS, microVM architecture — with lower cost, full data sovereignty, and native Kubernetes integration.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:09:36+00:00

### Short excerpt (up to 300 words)

> **中文** · English

### README headings

- AWS Self-Hosted AI Agent Sandbox Platform
- 项目简介
- 适用场景
- 控制台 Portal（Demo Dashboard）
- 核心优势
- 1. 裸机保真度（microVM 不是容器）
- 2. 成本控制：快照 = 成本杠杆
- 2.5 内存回收：virtio-balloon（让内存超分不随时间失效）
- 3. 暖池（Warm Pool）：create 永远秒级，冷启动对用户透明
- 3.5 自动休眠 / 唤醒（auto-sleep / auto-wake）：没流量自己睡，来请求自动醒，对齐 fly.io
- 4. API 开发者友好性
- 创建沙盒（幂等）
- 等待就绪
- 挂起（快照 + 释放内存）
- 恢复（同机 ~1.2s 读本地 EBS；跨机从 S3 拉,默认已上传）
- 执行命令
- 端口暴露（vibe coding / web 预览）—— 任意端口,经反代访问沙盒内服务
- 文件上传 / 下载（base64 over exec,适合中小文件 ≤10MB）
- 自定义镜像 / rootfs 模板 —— create 时按 image 选不同根文件系统
- 5. 安全性
- 6. 高可用编排（控制面自愈，非"手搓 POC"）
- 与主流方案对比
- 为什么每个 sandbox 不是一个 Pod
- 架构概览
- 可观测性
- 快速开始（Agent 部署指南）
- 后期运维提示词
- 本地冒烟测试
- 无需 AWS，本地直接跑。在仓库根目录执行；Python 版本见 .python-version(3.12，与镜像一致)
- 期望(Python 3.12)：控制面 63/63 + CRD/operator 16/16 + recovery 15/15 + node-agent auth 3/3

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: AWS Self-Hosted AI Agent Sandbox Platform

> **中文** · English

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 829,276 |
| HCL | 191,636 |
| Shell | 145,741 |
| TypeScript | 123,659 |
| CSS | 22,827 |
| Dockerfile | 981 |
| JavaScript | 728 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- node-agent/Dockerfile (capture: captured)
- portal/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, eslint, eslint-config-next, next, react, react-dom, typescript
- sandbox-api/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 1
- Last updated: 2026-11-09T10:19:31Z
- Last pushed: 2026-11-09T08:13:54Z
- Topics: agent-sandbox, eks, firecracker, sandbox

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-self-hosted-sandbox)
- [README](https://github.com/aws-samples/sample-aws-self-hosted-sandbox/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-self-hosted-sandbox/issues)
- [Releases](https://github.com/aws-samples/sample-aws-self-hosted-sandbox/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
