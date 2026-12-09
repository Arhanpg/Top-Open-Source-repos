# aws-samples/sample-data-agent-on-duckdb

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-data-agent-on-duckdb](https://github.com/aws-samples/sample-data-agent-on-duckdb)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-data-agent-on-duckdb/blob/main/README.md)
- README blob SHA: 2f6fdd09e6253939311a8c9d61bff368cf76c1c4
- README bytes captured: 64992
- README truncated at capture limit: False
- Repository ID: 1354555923
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Governed data agent on Amazon Bedrock AgentCore: DuckDB embedded in the agent reads Amazon S3 Tables in place; row/column governance and a cost gate are compiled into every SQL statement before it runs, with AWS Lake Formation as the policy authority.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:53:13+00:00

### Short excerpt (up to 300 words)

> UI / CLI ──▶ Python 3.11–3.13 (3.14 lacks See CONTRIBUTING for how

### README headings

- Data Agent on DuckDB
- The workload: a conversation, not one perfect SQL
- Why the engine lives in the agent process
- Architecture: six layers and a +1
- L1 Scheduling — one session, one microVM, one person
- L2 Semantic — stable definitions compiled to SQL, owned by you
- L3 Context — seven gates, each closing a real failure mode
- L4 Governance — governance is a rewrite, Lake Formation is the policy authority
- Lake Formation as the policy authority
- Governance coverage matrix
- L5 Compute — one engine for the lake and every other source
- L6 Storage — S3 Tables managed Iceberg, read in place with one ATTACH
- +1 Evaluation and operations — keeping it right after release
- Scenarios
- Scenario 1 — on-chain fund-flow investigation
- Scenario 2 — cloud-ops investigation on the account's own AWS exports
- Try it from the terminal
- → the engine's Binder Error verbatim, then: Hint: column `user_agent` exists on: cloudtrail_events.
- (as `secops`, who may not read that table, the same query gets NO hint — nothing leaks)
- Evaluation and observability
- Prerequisites
- Deploy
- 1. Infrastructure (S3 Tables bucket, DuckLake bucket, Cognito pool, exec role, logs)
- outputs: TableBucketArn, GlueCatalogId, DuckLakeCatalog, LabelsPrefix, OpsPrefix,
- ExecutionRoleArn, CognitoDiscoveryUrl, CognitoAudience
- 2. Load the sample data (DuckDB itself writes the Iceberg table — no Spark/Glue job)
- Run on AWS-side compute for speed (reads the public us-east-2 dataset over the backbone).
- 2b. (optional) Cloud-ops scenario — curate your own exports to Parquet with DuckDB.
- Deploy the stack with -c opsSourceBuckets=<cur-bucket>,<cloudtrail-bucket> so the
- runtime role may read them; run this on AWS-side compute.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture: six layers and a +1

> UI / CLI ──▶

### Technology and requirements: Prerequisites

> Python 3.11–3.13 (3.14 lacks

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 857,041 |
| Shell | 13,282 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyJWT, bedrock-agentcore, boto3, duckdb, mcp, sqlglot, strands-agents
- requirements.txt (capture: captured) — dependency clues: PyJWT, bedrock-agentcore, boto3, duckdb, mcp, sqlglot, strands-agents
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- ui/requirements.txt (capture: captured) — dependency clues: boto3, requests, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-12-03T10:58:46Z
- Last pushed: 2026-11-02T03:49:09Z
- Topics: ai-agents, amazon-bedrock, apache-iceberg, aws, bedrock-agentcore, data-analytics, data-governance, duckdb, ducklake, lake-formation, s3-tables, sample-code, strands-agents, text-to-sql

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-data-agent-on-duckdb)
- [README](https://github.com/aws-samples/sample-data-agent-on-duckdb/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-data-agent-on-duckdb/issues)
- [Releases](https://github.com/aws-samples/sample-data-agent-on-duckdb/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
