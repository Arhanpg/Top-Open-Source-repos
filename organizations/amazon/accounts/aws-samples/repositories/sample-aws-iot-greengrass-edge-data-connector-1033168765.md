# aws-samples/sample-aws-iot-greengrass-edge-data-connector

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-iot-greengrass-edge-data-connector](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector/blob/main/README.md)
- README blob SHA: 1bc3d3f0659ffdc75101a090c8323bdbc01439e0
- README bytes captured: 13091
- README truncated at capture limit: False
- Repository ID: 1033168765
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

edge data acquisition solution with database CDC, SFTP server, and periodical polling

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:46:47+00:00

### Short excerpt (up to 300 words)

> 1. The development and See CONTRIBUTING for more

### README headings

- aws-iot-greengrass-edge-dataconnector
- IoT Greengrass CDC 完整解决方案
- 🏗️ 架构概述
- Architecture diagram
- 📦 组件说明
- 1. Debezium Embedded组件 (`com.example.DebeziumEmbeddedComponent`)
- 2. MySQL轮询组件 (`com.example.MySQLToS3Component`)
- 3. SFTP同步组件 (`com.example.SFTPToS3Component`)
- 🚀 快速开始
- 前置条件
- 一键部署
- 1. 克隆或下载项目
- 2. 配置环境变量
- 3. 构建所有组件
- 4. 部署所有组件
- 5. 运行测试验证
- 分步部署
- 构建单个组件
- 部署单个组件
- 运行特定测试
- 📁 项目结构
- ⚙️ 配置说明
- 全局配置 (`config/global-config.env`)
- AWS配置
- MySQL配置
- SFTP配置
- 组件版本
- 部署配置 (`config/deployment-template.json`)
- 🔧 构建系统
- 构建脚本功能

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture diagram

> 1. The development and

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 48,754 |
| Python | 40,984 |
| Java | 26,901 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- components/debezium-embedded/build.gradle (capture: captured)
- components/sftp-to-s3/requirements.txt (capture: captured) — dependency clues: boto3, paramiko, stream-manager

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2025-09-10T14:13:55Z
- Last pushed: 2025-09-10T14:13:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector)
- [README](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector/issues)
- [Releases](https://github.com/aws-samples/sample-aws-iot-greengrass-edge-data-connector/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
