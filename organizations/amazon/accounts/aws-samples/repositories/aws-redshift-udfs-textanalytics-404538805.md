# aws-samples/aws-redshift-udfs-textanalytics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-redshift-udfs-textanalytics](https://github.com/aws-samples/aws-redshift-udfs-textanalytics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-redshift-udfs-textanalytics/blob/main/README.md)
- README blob SHA: 9bf5f46d1782742079d140f675cc5901cca20875
- README bytes captured: 15819
- README truncated at capture limit: False
- Repository ID: 404538805
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:39:50+00:00

### Short excerpt (up to 300 words)

> Install the prebuilt Lambda

### README headings

- Amazon Redshift UDFs for text translation and analytics using Amazon Comprehend and Amazon Translate
- Deploying the UDFs
- Install pre-built UDFs from the AWS Serverless Application Repository (SAR)
- Build and Install UDF from source
- How the UDF works
- Optimizing cost
- Functions
- Translate Text
- f\_translate\_text(text_col VARCHAR, sourcelang VARCHAR, targetlang VARCHAR, terminologyname VARCHAR) RETURNS VARCHAR
- Detect Language
- f\_detect\_dominant\_language(text_col VARCHAR) RETURNS VARCHAR
- f\_detect\_dominant\_language\_all(text_col VARCHAR) RETURNS VARCHAR
- Detect Sentiment
- f\_detect\_sentiment(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- f\_detect\_sentiment\_all(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- Detect and Redact Entities
- f\_detect\_entities(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- f\_detect\_entities\_all(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- f\_redact\_entities(text_col VARCHAR, lang VARCHAR, type VARCHAR) RETURNS VARCHAR
- Detect and Redact PII
- f\_detect\_pii\_entities(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- f\_detect\_pii\_entities\_all(text_col VARCHAR, lang VARCHAR) RETURNS VARCHAR
- f\_redact\_pii\_entities(text_col VARCHAR, lang VARCHAR, type VARCHAR) RETURNS VARCHAR
- Use case tutorial
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install pre-built UDFs from the AWS Serverless Application Repository (SAR)

> Install the prebuilt Lambda

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 80,688 |
| Shell | 3,190 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: aws-lambda-java-core, bom, comprehend, gson, json, maven-shade-plugin, maven-shade-plugin.log4j2-cachefile-transformer, slf4j-api, slf4j-log4j12, textanalyticsudfs, translate

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-02-04T22:09:37Z
- Last pushed: 2023-11-14T23:26:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-redshift-udfs-textanalytics)
- [README](https://github.com/aws-samples/aws-redshift-udfs-textanalytics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-redshift-udfs-textanalytics/issues)
- [Releases](https://github.com/aws-samples/aws-redshift-udfs-textanalytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
