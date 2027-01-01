# awslabs/dsql-migration-toolkit

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dsql-migration-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:23:40+00:00

## Project purpose

_Language: **English** | 한국어 | 日本語_

## Why this project is used

Guided, web-based toolkit for migrating Amazon RDS / Aurora MySQL to Amazon Aurora DSQL — assess, convert schema, bulk-load,   optionally stream changes with CDC, and validate. Optional AI assistance via Amazon Bedrock

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, certifi, cloudwatch, connect-api, debezium-api, debezium-connector-mysql, debezium-connector-postgres, debezium-core, dsql, dsql-sink-connector, dsql-source-converters, junit-jupiter, kafka-clients, maven-shade-plugin, maven-surefire-plugin, mysql-connector-j, nicegui, postgresql, psycopg, pydantic, pymysql, pyyaml, slf4j-api, sqlalchemy, sqlglot, tomli
- Build/package tools: Docker build configuration, Maven project manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dsql_migrator/cli/main.py, src/dsql_migrator/ui/app.py, connectors/dsql-sink/src/main/java/dev/dsqlmigrator/connect/AwsDsqlTokenSource.java, connectors/dsql-sink/src/main/java/dev/dsqlmigrator/connect/Batches.java

## Setup and usage

- Quick start: | | **Local** | **ECS Fargate** | **EC2 (from source)** |
- Quick start: | Best for | Evaluation, small migrations | Real / large-scale migrations | No VPN and no domain, or no containers/ECR allowed |
- Quick start: | Setup | uv sync + run | One command, no image build | One command, no image |
- Quick start: | Data path | Through your machine | Stays in AWS | Stays in AWS |
- Quick start: | Guide | below | Deploy on ECS Fargate | Run on a single EC2 host |
- Quick start: To run it locally, with AWS credentials in your shell and network access to both databases:
- Quick start: git clone https://github.com/awslabs/dsql-migration-toolkit.git
- Quick start: cd dsql-migration-toolkit

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/dsql-migration-toolkit/blob/main/README.md
- README SHA: 49aa24fd52a2c87ff894959e5bdd57acaa5119ae
- Manifests: pyproject.toml, deploy/Dockerfile, connectors/dsql-sink/pom.xml, connectors/source-converters/pom.xml
- Sampled source files: src/dsql_migrator/cli/main.py, src/dsql_migrator/ui/app.py, connectors/dsql-sink/src/main/java/dev/dsqlmigrator/connect/AwsDsqlTokenSource.java, connectors/dsql-sink/src/main/java/dev/dsqlmigrator/connect/Batches.java
- Git tree state: captured
- Evidence fingerprint: 4555ac3e7fbdad57a66f3a36d1195ce7f24be01661f4a89e0471b2dfcc2ec5ed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
