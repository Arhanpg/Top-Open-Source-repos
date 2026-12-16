# aws-samples/amazon-s3-resumable-upload

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/amazon-s3-resumable-upload](https://github.com/aws-samples/amazon-s3-resumable-upload)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/amazon-s3-resumable-upload/blob/main/README.md)
- README blob SHA: 84553f3e719866b559bd43822f6ca93f63117263
- README bytes captured: 17491
- README truncated at capture limit: False
- Repository ID: 238313308
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

S3 Resumable Migration Version 2 ( S3 断点续传迁移 Version 2)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T07:15:44+00:00

### Short excerpt (up to 300 words)

> English README: README.en.md s3trans 是一个多线程、支持断点续传的对象存储传输工具，适合批量大文件的上传、下载和跨对象存储迁移。支持 Amazon S3、阿里云 OSS、腾讯云 COS、Google GCS、华为云 OBS 等兼容 S3 API 的对象存储。 V2 用 Golang 重写，同一个程序通过参数切换不同场景： 单机上传、单机下载、S3 到 S3 传输 集群模式下的扫描节点（对比源和目的，把任务发到 SQS）

### README headings

- Amazon S3 Resumable Transfer V2（Amazon S3 断点续传传输 V2）
- 目录
- 功能特性
- 传输性能
- 源和目的
- 对比与任务控制
- 快速开始
- 1. 安装 Go 和 Git
- 2. 下载并编译
- 3. 查看帮助
- 单机使用
- 凭证与 Region
- 从 S3 下载到本地
- 使用 default profile
- 使用 EC2 IAM Role，需指定 Region
- 指定 profile
- 从本地上传到 S3
- 使用 default profile
- 使用 EC2 IAM Role，需指定 Region
- 指定 profile
- S3 到 S3
- 源端使用 default profile 或 EC2 IAM Role，需指定源 Region
- 非 AWS 的 S3 兼容存储
- 常用参数组合
- 先统计再传输（DRYRUN）
- 排除列表
- 集群模式
- 扫描节点（SQS_SEND）
- 传输节点（SQS_CONSUME）
- 从 Presign URL 或 URL 列表下载

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Amazon S3 Resumable Transfer V2（Amazon S3 断点续传传输 V2）

> English README: README.en.md s3trans 是一个多线程、支持断点续传的对象存储传输工具，适合批量大文件的上传、下载和跨对象存储迁移。支持 Amazon S3、阿里云 OSS、腾讯云 COS、Google GCS、华为云 OBS 等兼容 S3 API 的对象存储。 V2 用 Golang 重写，同一个程序通过参数切换不同场景： 单机上传、单机下载、S3 到 S3 传输 集群模式下的扫描节点（对比源和目的，把任务发到 SQS）

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 101,554 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go, github.com/fsnotify/fsnotify, github.com/google/uuid, github.com/hashicorp/hcl, github.com/inconshreveable/mousetrap, github.com/jmespath/go-jmespath, github.com/magiconair/properties, github.com/mattn/go-sqlite3, github.com/mitchellh/mapstructure, github.com/pelletier/go-toml/v2, github.com/sagikazarmark/locafero, github.com/sagikazarmark/slog-shim, github.com/sourcegraph/conc, github.com/spf13/afero, github.com/spf13/cast, github.com/spf13/cobra, github.com/spf13/pflag, github.com/spf13/viper, github.com/subosito/gotenv, go.uber.org/atomic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 180
- Forks at capture: 93
- Last updated: 2026-11-19T08:10:08Z
- Last pushed: 2026-12-12T15:06:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/amazon-s3-resumable-upload)
- [README](https://github.com/aws-samples/amazon-s3-resumable-upload/blob/main/README.md)
- [Issues](https://github.com/aws-samples/amazon-s3-resumable-upload/issues)
- [Releases](https://github.com/aws-samples/amazon-s3-resumable-upload/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
