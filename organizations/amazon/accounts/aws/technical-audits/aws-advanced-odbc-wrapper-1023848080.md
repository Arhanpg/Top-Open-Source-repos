# aws/aws-advanced-odbc-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-odbc-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T23:54:41+00:00

## Project purpose

The Amazon Web Services (AWS) Advanced ODBC Wrapper is complementary to existing ODBC drivers and aims to extend the functionality of these driver to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora. In other words, the AWS Advanced ODBC Wrapper does not connect directly to any database, but enables support of AWS and Aurora functionalities on top of an underlying ODBC driver of the user's choice. This approach enables service-specific enhancements, without requiring users to change their workflow and existing ODBC driver tooling.

## Why this project is used

The Amazon Web Services Advanced ODBC Wrapper is complementary to and extends the functionality of existing ODBC drivers to help an application take advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, CMake, C, Shell, PowerShell, GDB
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-advanced-python-wrapper, boto3, deepdiff, mysql-connector-python, orderly-set, psycopg
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: driver/dialect/dialect.h, driver/dialect/dialect_aurora_dsql.h, driver/dialect/dialect_aurora_mysql.h, driver/dialect/dialect_aurora_postgres.h

## Setup and usage

- Getting Started: For more information on how to download the AWS Advanced ODBC Wrapper, minimum requirements to use it, and how to integrate it within your project and with your ODBC driver of choice, please visit the Getting Started page.

## Limitations and caveats

- Contributing and Reporting Security Issues: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-odbc-wrapper/blob/main/README.md
- README SHA: b2a7d72ece33ecdb150ccf52bec527b1d49ba7a9
- Manifests: CMakeLists.txt, driver/CMakeLists.txt, scripts/requirements.txt, test/compatibility/CMakeLists.txt, test/compatibility/requirements.txt, test/integration/CMakeLists.txt
- Sampled source files: driver/dialect/dialect.h, driver/dialect/dialect_aurora_dsql.h, driver/dialect/dialect_aurora_mysql.h, driver/dialect/dialect_aurora_postgres.h
- Git tree state: captured
- Evidence fingerprint: 323a18729e72fafe9087a2c4434d4be5abc758cc544ccb09903d2b5d2e76ff66

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
