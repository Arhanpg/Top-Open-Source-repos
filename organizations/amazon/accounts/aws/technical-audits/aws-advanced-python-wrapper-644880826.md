# aws/aws-advanced-python-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-python-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:27:04+00:00

## Project purpose

Hosting a database cluster in the cloud via Aurora is able to provide users with sets of features and configurations to obtain maximum performance and availability, such as database failover. However, at the moment, most existing drivers do not currently support those functionalities or are not able to entirely take advantage of it.

## Why this project is used

The AWS Advanced Python Driver is complementary to and extends the functionality of an existing Python database driver to help an application take advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Java, HTML, Shell, PLpgSQL
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-xray-sdk, boto3, cryptography, opentelemetry-api, opentelemetry-sdk, requests, resourcebundle, sqlglot, toml
- Build/package tools: Gradle Kotlin build file, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/next_rc_number.py, aws_advanced_python_wrapper/__init__.py, aws_advanced_python_wrapper/_dbapi.py, aws_advanced_python_wrapper/aio/__init__.py

## Setup and usage

- Getting Started: To start using the wrapper with Psycopg, you need to pass Psycopg's connect function to the AwsWrapperConnection#connect method as shown in the following example:
- Getting Started: from aws_advanced_python_wrapper import AwsWrapperConnection
- Getting Started: from psycopg import Connection
- Getting Started: with AwsWrapperConnection.connect(
- Getting Started: "host=database.cluster-xyz.us-east-1.rds.amazonaws.com dbname=db user=john password=pwd",
- Getting Started: wrapper_dialect="aurora-pg",
- Getting Started: awscursor = awsconn.cursor()
- Getting Started: awscursor.execute("SELECT pg_catalog.aurora_db_instance_identifier()")

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-python-wrapper/blob/main/README.md
- README SHA: 0307a904350f12fcc08594bfe7b2708aed6b9adf
- Manifests: pyproject.toml, tests/integration/host/build.gradle.kts
- Sampled source files: .github/scripts/next_rc_number.py, aws_advanced_python_wrapper/__init__.py, aws_advanced_python_wrapper/_dbapi.py, aws_advanced_python_wrapper/aio/__init__.py
- Git tree state: captured
- Evidence fingerprint: 7e33038e4f076ed654b4a6a6b82236c7b795226cd7ecaef0a86370c472fb37e5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
