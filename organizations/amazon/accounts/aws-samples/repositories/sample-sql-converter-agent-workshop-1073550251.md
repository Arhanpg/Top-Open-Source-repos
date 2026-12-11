# aws-samples/sample-sql-converter-agent-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sql-converter-agent-workshop](https://github.com/aws-samples/sample-sql-converter-agent-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sql-converter-agent-workshop/blob/main/README.md)
- README blob SHA: e73fec0a99bee9584c056d27378428f5a4884e15
- README bytes captured: 30024
- README truncated at capture limit: False
- Repository ID: 1073550251
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:20:11+00:00

### Short excerpt (up to 300 words)

> 本サンプルスクリプトは、AI エージェントを用いて、 Oracle Database 向けの SQL を Amazon Aurora PostgreSQL 向けに変換するためのスクリプトです。 AWS CDK を使用して Oracle XE on EC2 と Aurora PostgreSQL のデータベースを構築し、ルールベースの SQL 変換ツールである AWS

### README headings

- SQL Converter Agent Workshop
- 🏗️ アーキテクチャ概要
- 📋 前提条件
- 必要な環境
- 実行環境
- 🚀 セットアップ手順
- 0. AWS CDKのインストール
- CDK のインストール
- 1. リポジトリのクローン
- 2. CDK 依存関係のインストール
- CDK依存関係のインストール
- sample-sql-converter-agent-workshop ディレクトリで実行してください
- 3. 必要ファイルの準備
- Oracle Database RPM ファイル
- 4. デプロイ
- 5. 接続確認
- Oracle Database接続テスト
- PostgreSQL接続テスト
- 接続情報を環境変数に設定
- 対話モードで接続（終了は \q）
- SQLファイルを実行する例
- 6. Kiro CLI へのログイン
- 実行後、表示される指示に従う
- 7. エージェントの登録
- 🤖 SCAW2.0: Kiro CLI エージェントを使用した変換
- 変換の考え方
- 前半（対話的変換：Worker）
- DBオブジェクトの変換 (`scaw-migration-db`)
- アプリケーションSQLの変換 (`scaw-migration-app`)
- 後半（一括変換：Batch）、実プロジェクトを想定した大規模並列変換

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: SQL Converter Agent Workshop

> 本サンプルスクリプトは、AI エージェントを用いて、 Oracle Database 向けの SQL を Amazon Aurora PostgreSQL 向けに変換するためのスクリプトです。 AWS CDK を使用して Oracle XE on EC2 と Aurora PostgreSQL のデータベースを構築し、ルールベースの SQL 変換ツールである AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PLpgSQL | 333,550 |
| Python | 308,617 |
| PLSQL | 270,552 |
| Shell | 35,485 |
| TypeScript | 25,229 |
| Java | 18,623 |
| JavaScript | 157 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: black, boto3, colorama, oracledb, psycopg
- agent/pyproject.toml (capture: captured) — dependency clues: boto3, mcp, oracledb, pglast, psycopg, tree-sitter-language-pack
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, eslint-config-prettier, jest, prettier, prettier-plugin-organize-imports, run, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 2
- Last updated: 2026-10-23T07:12:47Z
- Last pushed: 2026-12-03T06:21:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sql-converter-agent-workshop)
- [README](https://github.com/aws-samples/sample-sql-converter-agent-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sql-converter-agent-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-sql-converter-agent-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
