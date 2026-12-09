# aws-samples/sample-energy-data-platform-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-energy-data-platform-on-aws](https://github.com/aws-samples/sample-energy-data-platform-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-energy-data-platform-on-aws/blob/main/README.md)
- README blob SHA: 0e05b3178a83d54e1cd8c4a4bb13888662ea50b0
- README bytes captured: 8278
- README truncated at capture limit: False
- Repository ID: 1113145348
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:21:37+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Energy Data on AWS
- 架构概览
- 数据流
- 前置要求
- 部署步骤
- 阶段1: 部署基础设施 (~5分钟)
- 阶段2a: 部署MSK服务 (~20-30分钟)
- 阶段2b: 部署InfluxDB服务 (~10-15分钟)
- 阶段3: 部署IoT集成 (~3分钟)
- 部署后配置
- 1. 关联Secret到MSK
- 2. 创建Kafka Topic
- 在Bastion中执行
- 3. 配置Lambda Event Source
- 4. 初始化InfluxDB
- 5. 测试端到端数据流
- 发送IoT消息
- 查看Lambda日志
- 在Bastion中验证Kafka消息
- 模拟真实并发场景
- 已部署资源
- 阶段1 - InfrastructureStack
- 阶段2a - DataServicesStack
- 阶段2b - InfluxDBStack
- 阶段3 - IoTIntegrationStack
- 资源清理
- 先删除Lambda Event Source Mapping
- 删除Stack (按相反顺序)
- 故障排查
- MSK连接问题

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 23,503 |
| JavaScript | 3,442 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- stage1-infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- stage2a-msk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- stage2b-influxdb/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- stage3-iot-integration/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2025-12-10T01:36:58Z
- Last pushed: 2026-03-02T07:56:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-energy-data-platform-on-aws)
- [README](https://github.com/aws-samples/sample-energy-data-platform-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-energy-data-platform-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-energy-data-platform-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
