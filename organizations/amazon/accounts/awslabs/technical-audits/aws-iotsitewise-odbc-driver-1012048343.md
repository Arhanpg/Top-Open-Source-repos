# awslabs/aws-iotsitewise-odbc-driver

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iotsitewise-odbc-driver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:08:44+00:00

## Project purpose

The ODBC driver for the Amazon Iot SiteWise serverless time series database provides an SQL-relational interface for developers and BI tool users.

## Why this project is used

The ODBC driver for the Amazon Iot SiteWise serverless time series database provides an SQL-relational interface for developers and BI tool users.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, PowerShell, Shell, Batchfile, C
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

- Setup and Usage: To setup and use the Iot SiteWise ODBC driver, follow these directions.
- Setup and Usage: See Azure Active Directory set-up guide for setting up Azure AD account and
- Setup and Usage: connecting to Iot SiteWise. See Okta set-up guide for setting up Okta account and
- Setup and Usage: connecting to Iot SiteWise.
- Setup and Usage: See PowerBI oveview for using PowerBI with Iot
- Setup and Usage: SiteWise ODBC driver and connector.
- Setup and Usage: See performance testing setup for setting up and running performance tests.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Known Issues: 1. Iot SiteWise does not support fully qualified table names. Iot SiteWise ODBC driver reports databases as schemas
- Known Issues: instead of catalogs by default, as a result, tools like Tableau may not work as expected. For details,
- Known Issues: see odbc-support-and-limitations.
- Known Issues: 2. The Iot SiteWise ODBC driver is a unicode driver and will convert non-ANSI characters from data sources to ANSI; the
- Known Issues: environment variable ANSI_STRING_ONLY can be set to TRUE to indicate a data source only uses ANSI characters and
- Known Issues: skip conversion. For details, see unicode-support.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iotsitewise-odbc-driver/blob/main/README.md
- README SHA: 56c8f541c5002fb5306dea8d9237ea2fb63da596
- Manifests: performance/CMakeLists.txt, src/CMakeLists.txt, performance/PerformanceHelper/CMakeLists.txt, performance/PTODBCExecution/CMakeLists.txt, performance/PTODBCResults/CMakeLists.txt, src/odbc/CMakeLists.txt
- Sampled source files: src/odbc/include/ignite/common/include/common/big_integer.h, src/odbc/include/ignite/common/include/common/bits.h, src/odbc/include/ignite/common/include/common/concurrent.h, src/odbc/include/ignite/common/include/common/decimal.h
- Git tree state: captured
- Evidence fingerprint: a6d8cbf77fa0b4733e903b75e9940354cbf434be43d97b584c544a0357642ef3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
