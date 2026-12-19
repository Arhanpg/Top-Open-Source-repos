# aws/aws-mysql-odbc

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-mysql-odbc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:26:13+00:00

## Project purpose

**The Amazon Web Services (AWS) ODBC Driver for MySQL** allows an application to take advantage of the features of clustered MySQL databases. It is based on and can be used as a drop-in compatible for the MySQL Connector/ODBC driver, and is compatible with all MySQL deployments.

## Why this project is used

The Amazon Web Services (AWS) ODBC Driver for MySQL allows an application to take advantage of the features of clustered MySQL databases. It is based on and can be used as a drop-in compatible for the MySQL Connector/ODBC driver, and is compatible with all MySQL deployments.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, CMake, Pascal, Java, Shell, Puppet, PowerShell, Perl, Makefile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: setupgui/windows/main.cpp, cmake/getmysqlversion.c, cmake/havelpcwstr.c, cmake/needdl.c

## Setup and usage

- Getting Started: For more information on how to install and configure the AWS ODBC Driver for MySQL, please visit the Getting Started page.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-mysql-odbc/blob/main/README.md
- README SHA: 2216f9afdc3e5267a0599ff48adc1f6a898b1225
- Manifests: CMakeLists.txt, dltest/CMakeLists.txt, driver/CMakeLists.txt, installer/CMakeLists.txt, integration/CMakeLists.txt, mysql_strings/CMakeLists.txt
- Sampled source files: setupgui/windows/main.cpp, cmake/getmysqlversion.c, cmake/havelpcwstr.c, cmake/needdl.c
- Git tree state: captured
- Evidence fingerprint: baf52d11ba6a608d873badce76931786079afdc3dacc40f4ac15feaf093c2b15

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
