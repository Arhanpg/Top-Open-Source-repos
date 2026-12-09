# aws-samples/sample-eks-enterprise-quickstart

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-enterprise-quickstart](https://github.com/aws-samples/sample-eks-enterprise-quickstart)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-enterprise-quickstart/blob/main/README.md)
- README blob SHA: 929f398dfed0e779b1e51a2abb6022a21a8cc7c1
- README bytes captured: 17582
- README truncated at capture limit: False
- Repository ID: 1251915686
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Production-grade Amazon EKS cluster deployment with Pod Identity, GPU/EFA, Karpenter, and CSI drivers — terraform-first.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:59:12+00:00

### Short excerpt (up to 300 words)

> 生产级 AWS EKS 集群自动化部署方案，支持私有 API 访问、LVM 存储配置、Pod Identity 认证。

### README headings

- EKS 集群自动化部署
- 方向声明
- 🚀 快速开始
- 前置要求
- Terraform 部署（推荐）
- 1. 一次性 bootstrap state backend (S3 bucket + DynamoDB lock table)
- bucket 名称全局唯一，建议带账号 ID 后缀；锁表默认派生为 "${bucket}-lock"。
- 2. 配置变量
- 3. apply
- 4. 验证（需要 kubectl 已配好）
- 🏗️ 架构特性
- 核心功能
- 集群架构
- 📦 已集成组件
- 📋 部署流程
- 模块/脚本说明
- 🎯 非交互模式（自动化）
- 创建堡垒机（仍在 scripts/）
- legacy 部署（不推荐用于新集群）
- 测试脚本
- ✅ 快速验证
- 1. 查看集群状态
- 2. 测试 EBS CSI Driver
- 3. 测试 Load Balancer Controller
- 🔧 故障排查
- 问题 1: kubectl 无法连接集群
- 问题 2: Session Manager 无法连接堡垒机
- 问题 3: 节点无法加入集群
- 1. 查看节点状态
- 2. 检查安全组

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: EKS 集群自动化部署

> 生产级 AWS EKS 集群自动化部署方案，支持私有 API 访问、LVM 存储配置、Pod Identity 认证。

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 607,639 |
| Shell | 490,565 |
| Smarty | 22,991 |
| Go Template | 4,230 |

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
- Stars at capture: 9
- Forks at capture: 5
- Last updated: 2026-12-02T07:08:33Z
- Last pushed: 2026-12-02T14:39:34Z
- Topics: aws, efa, eks, gpu, karpenter, kubernetes, pod-identity, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-enterprise-quickstart)
- [README](https://github.com/aws-samples/sample-eks-enterprise-quickstart/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-enterprise-quickstart/issues)
- [Releases](https://github.com/aws-samples/sample-eks-enterprise-quickstart/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
