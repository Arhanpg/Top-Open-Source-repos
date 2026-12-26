# aws/duckdb-redshift

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/duckdb-redshift
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:15:24+00:00

## Project purpose

The Amazon Redshift extension for DuckDB, named redshift, lets you run Amazon Redshift SQL from a DuckDB session. DuckDB is an in-process analytical database. The extension sends your SQL statements to Amazon Redshift as written, where they run with Amazon Redshift SQL syntax and rules. DuckDB receives the results. You can then filter or aggregate them, join them with local data, write them to Parquet, or store them in a DuckDB table. Use it when a query on data that Amazon Redshift can read outgrows the machine that runs DuckDB. Amazon Redshift runs the query on its own compute, and the result comes back to your DuckDB session to join with your local files.

## Why this project is used

The Amazon Redshift extension for DuckDB, named redshift, lets you run Amazon Redshift SQL from a DuckDB session. DuckDB is an in-process analytical database. The extension sends your SQL statements to Amazon Redshift as written, where they run with Amazon Redshift SQL syntax and rules. DuckDB receives the results. You can then filter or aggregate them, join them with local data, write them to Parquet, or store them in a DuckDB table. Use it when a query on data that Amazon Redshift can read outgrows the machine that runs DuckDB. Amazon Redshift runs the query on its own compute, and the result comes back to your DuckDB session to join with your local files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Shell, Python, CMake, Makefile, C, Assembly
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/include/redshift_attach.hpp, src/include/redshift_attach_aws_forms.hpp, src/include/redshift_attach_path.hpp, src/include/redshift_aws_secret.hpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Platforms: Builds are available for linux_amd64, linux_arm64, osx_arm64, osx_amd64, and
- Platforms: windows_amd64, for DuckDB v2.0.1. Platforms and the embedded driver lists
- Platforms: what each platform's hosts need.
- Security: To report a security issue, see SECURITY.md. For how to run the extension safely, see
- Security: Security considerations.

## Evidence and provenance

- README: https://github.com/aws/duckdb-redshift/blob/main/README.md
- README SHA: 1e303d6e57219f8affd80b1184d5b49e43296415
- Manifests: CMakeLists.txt, Makefile
- Sampled source files: src/include/redshift_attach.hpp, src/include/redshift_attach_aws_forms.hpp, src/include/redshift_attach_path.hpp, src/include/redshift_aws_secret.hpp
- Git tree state: captured
- Evidence fingerprint: 6d266edc998e807e074fb2b148d94d1710daea8e8548efb2fd6a41a3f14f0a41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
