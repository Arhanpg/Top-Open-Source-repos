# aws-samples/sample-kingfisher

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kingfisher](https://github.com/aws-samples/sample-kingfisher)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kingfisher/blob/main/README.md)
- README blob SHA: 811b786466d528de4a64ea08ed0d9aa42b90546b
- README bytes captured: 28201
- README truncated at capture limit: False
- Repository ID: 1444451605
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Kingfisher — a big-data governance and development platform deployed with the AWS CDK into your own AWS account: one control-plane region, N execution regions, data never leaves its region. Data integration, development, scheduling, governance, natural-language analytics and FinOps on managed AWS services.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:13:16+00:00

### Short excerpt (up to 300 words)

> **Entry chain**: CloudFront is Every page has an git clone --branch <release-tag> git clone --branch <release-tag> See CONTRIBUTING for more

### README headings

- Kingfisher — a big-data governance and development platform deployed into the customer's own AWS account (single account × multiple regions)
- 0. Start here: the user guide
- 1. Technical architecture (AWS service view)
- 1.1 Overview: one control plane × N data planes
- 1.2 Control plane: 23 CDK stacks in six layers
- 1.3 Execution-region data plane: one complete stack group per region
- 1.4 How multi-region works
- 2. Feature panorama (by menu)
- 3. Deployment (multi-region, production)
- 0) Get the release — must be a git clone (not a ZIP export without .git); a fresh clone must install dependencies first
- 1) Account pre-flight (❌ do not start before fixing; the two ignorable ❌ are listed in the guide, section 2) — the third argument is the planned execution region
- 2) Deploy the home region (one command, about 60–90 minutes) — guide section 3; BGP_DEPLOY_MODE must be given explicitly (production = no sample data, admin user only)
- To pre-authorise several execution regions at once: prefix EXEC_REGION_CANDIDATES=<region-1,region-2,...> (or all-enabled)
- 3) Post-deploy truth check (exit 0 is not enough; run it before changing the admin password) — guide section 4
- 4) For every additional execution region — guide section 5: in the console, System → Execution Environments → New: pick the region → Start deployment → "Detect initialization" → "Enable"
- If the region was not pre-authorised, authorise it once after the build succeeds: BGP_DEPLOY_MODE=production ./scripts/redeploy-platform.sh <profile> <home-region>
- 4. Documentation map
- 5. Repository structure and tech stack
- 6. Versions
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1.1 Overview: one control plane × N data planes

> **Entry chain**: CloudFront is

### Features and capabilities: 2. Feature panorama (by menu)

> Every page has an

### Getting started and usage: 0) Get the release — must be a git clone (not a ZIP export without .git); a fresh clone must install dependencies first

> git clone --branch <release-tag>

### Technology and requirements: 0) Get the release — must be a git clone (not a ZIP export without .git); a fresh clone must install dependencies first

> git clone --branch <release-tag>

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 14,822,121 |
| JavaScript | 964,953 |
| Python | 939,717 |
| Shell | 462,966 |
| Java | 37,044 |
| Dockerfile | 4,905 |
| CSS | 4,301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- flink-connector-modules/pom.xml (capture: captured) — dependency clues: bom, flink-connector-modules-parent, jackson-bom, maven-compiler-plugin, maven-shade-plugin
- flink-sql-runner-s3t-kafka/pom.xml (capture: captured) — dependency clues: avro, aws-kinesisanalytics-runtime, aws-msk-iam-auth, bom, flink-clients, flink-json, flink-metrics-dropwizard, flink-sql-connector-aws-kinesis-streams, flink-sql-connector-kafka, flink-sql-connector-mysql-cdc, flink-sql-runner-s3t-kafka, flink-streaming-java, flink-table-api-java-bridge, flink-table-planner-loader, flink-table-runtime, hadoop-common, iceberg-api, iceberg-aws, iceberg-core, iceberg-flink-1.20
- flink-sql-runner-s3t/pom.xml (capture: captured) — dependency clues: avro, aws-kinesisanalytics-runtime, bom, flink-clients, flink-json, flink-metrics-dropwizard, flink-sql-connector-aws-kinesis-streams, flink-sql-connector-mysql-cdc, flink-sql-runner-s3t, flink-streaming-java, flink-table-api-java-bridge, flink-table-planner-loader, flink-table-runtime, hadoop-common, iceberg-api, iceberg-aws, iceberg-core, iceberg-flink-1.20, logback-classic, logback-core
- flink-sql-runner/pom.xml (capture: captured) — dependency clues: aws-kinesisanalytics-runtime, flink-clients, flink-connector-files, flink-connector-jdbc, flink-json, flink-sql-connector-aws-kinesis-streams, flink-sql-runner, flink-streaming-java, flink-table-api-java-bridge, flink-table-planner-loader, flink-table-runtime, maven-compiler-plugin, maven-shade-plugin, mysql-connector-j
- infra/package.json (capture: captured) — dependency clues: aws-cdk, aws-cdk-lib, constructs, esbuild, ts-node, typescript
- platform/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-23T01:15:51Z
- Last pushed: 2026-12-06T06:51:50Z
- Topics: amazon-bedrock, amazon-emr, amazon-redshift, apache-airflow, apache-flink, apache-iceberg, aws, aws-cdk, aws-glue, big-data, data-governance, data-lake, data-lineage, data-platform, data-residency, finops, multi-region, nextjs, openmetadata, s3-tables

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kingfisher)
- [README](https://github.com/aws-samples/sample-kingfisher/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kingfisher/issues)
- [Releases](https://github.com/aws-samples/sample-kingfisher/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
