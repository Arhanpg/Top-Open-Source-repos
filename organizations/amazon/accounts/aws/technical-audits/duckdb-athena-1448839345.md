# aws/duckdb-athena

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/duckdb-athena
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:14:12+00:00

## Project purpose

Query Amazon Athena from DuckDB. Attach an Athena workgroup as a catalog, query its tables with SQL, and join the results with local data.

## Why this project is used

Query Amazon Athena from DuckDB. Attach an Athena workgroup as a catalog, query its tables with SQL, and join the results with local data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aws/athena_client.cpp, src/aws/athena_client.hpp, src/aws/credentials.cpp, src/aws/credentials.hpp

## Setup and usage

- Quick start: Run this in each session, using your region, workgroup, database, and table:
- Quick start: LOAD athena FROM aws.amazon.com;
- Quick start: ATTACH 'arn:aws:athena' AS ath (
- Quick start: Region 'us-west-2', WorkGroup 'my-workgroup'
- Quick start: SELECT * FROM ath.my_database.my_table LIMIT 10;
- Quick start: The aws extension loads on first use and uses your default AWS credentials.
- Quick start: For an optional secret with automatic refresh, run this before ATTACH:
- Quick start: CREATE OR REPLACE SECRET aws_identity (

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/duckdb-athena/blob/main/README.md
- README SHA: 4ac1924c71f7b7cae094acc849c814d1b5c80aa1
- Manifests: CMakeLists.txt, test/athena/CMakeLists.txt, test/fuzz/CMakeLists.txt, test/unit/CMakeLists.txt
- Sampled source files: src/aws/athena_client.cpp, src/aws/athena_client.hpp, src/aws/credentials.cpp, src/aws/credentials.hpp
- Git tree state: captured
- Evidence fingerprint: 3b4296a399f5f4148632d2c615c2539338879bf41a472a54e0d0028c672b2ed9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
