# awslabs/amazon-timestream-odbc-driver

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-timestream-odbc-driver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:36:38+00:00

## Project purpose

The ODBC driver for the Amazon Timestream serverless time series database provides an SQL-relational interface for developers and BI tool users.

## Why this project is used

The ODBC driver for the Amazon Timestream serverless time series database provides an SQL-relational interface for developers and BI tool users.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Power Query, CMake, PowerShell, Shell, Batchfile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/odbc/include/ignite/common/include/common/big_integer.h, src/odbc/include/ignite/common/include/common/bits.h, src/odbc/include/ignite/common/include/common/concurrent.h, src/odbc/include/ignite/common/include/common/decimal.h

## Setup and usage

- Setup and Usage: To setup and use the Timestream ODBC driver, follow these directions.
- Setup and Usage: See Azure Active Directory set-up guide for setting up Azure AD account and connecting to Timestream. See Okta set-up guide for setting up Okta account and connecting to Timestream.
- Setup and Usage: See PowerBI oveview for using PowerBI with Timestream ODBC driver and connector.
- Setup and Usage: See performance testing setup for setting up and running performance tests.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Known Issues: 1. Timestream does not support fully qualified table names. Timestream ODBC driver reports databases as catalogs instead of schemas by default, as a result, tools like Tableau may not work as expected. For example, Tableau does not include database name in the auto-generated queries to fetch data if databases are reported as catalogs. Users are rec
- Known Issues: 2. The Timestream ODBC driver is a unicode driver and will convert non-ANSI characters from data sources to ANSI; the environment variable ANSI_STRING_ONLY can be set to TRUE to indicate a data source only uses ANSI characters and skip conversion. For details, see unicode-support.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-timestream-odbc-driver/blob/main/README.md
- README SHA: c8f502dd3c3738a0c119508ac0e3e882af27c1d0
- Manifests: performance/CMakeLists.txt, src/CMakeLists.txt, performance/PerformanceHelper/CMakeLists.txt, performance/PTODBCExecution/CMakeLists.txt, performance/PTODBCResults/CMakeLists.txt, src/odbc/CMakeLists.txt
- Sampled source files: src/odbc/include/ignite/common/include/common/big_integer.h, src/odbc/include/ignite/common/include/common/bits.h, src/odbc/include/ignite/common/include/common/concurrent.h, src/odbc/include/ignite/common/include/common/decimal.h
- Git tree state: captured
- Evidence fingerprint: f5a0da255496d88d869839353f5dfe5ea3af77e46cc8d782455a68a03d7abed8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
