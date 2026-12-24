# aws/aws-pgsql-odbc

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-pgsql-odbc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:49:46+00:00

## Project purpose

**The Amazon Web Services (AWS) ODBC Driver for PostgreSQL** allows an application to take advantage of the features of clustered PostgreSQL databases. It is based on the PostgreSQL ODBC driver. This driver is compatible with the following platforms:

## Why this project is used

The Amazon Web Services (AWS) ODBC Driver for PostgreSQL allows an application to take advantage of the features of clustered PostgreSQL databases. It is based on the PostgreSQL ODBC driver, and is compatible with all PostgreSQL deployments.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, C++, PowerShell, Java, Rich Text Format, Makefile, Shell, M4, CMake, PLpgSQL, VBScript, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle Kotlin build file, CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws_errmsgs.h, bind.c, bind.h, catfunc.h

## Setup and usage

- Getting Started: For more information on how to start using the AWS ODBC Driver for PostgreSQL, please visit the Getting Started page.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-pgsql-odbc/blob/main/README.md
- README SHA: de32948608d6c357e6a01e47f99c1246f674450b
- Manifests: test_integration/CMakeLists.txt, testframework/build.gradle.kts
- Sampled source files: aws_errmsgs.h, bind.c, bind.h, catfunc.h
- Git tree state: captured
- Evidence fingerprint: 5aef051d235e10c1b89988414ac61953b47a24416a165c811124287947b9117c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
