# awslabs/conformance-tests-apache-iceberg

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/conformance-tests-apache-iceberg
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:55:09+00:00

## Project purpose

Generate a comprehensive variety of Apache Iceberg tables for testing compaction, compression, encoding, and cross-engine compatibility scenarios.

## Why this project is used

Generate Apache Iceberg tables and run orchestrated test workflows against them using various query engines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, duckdb, polars, pyarrow, pyiceberg, pyspark, pytz, pyyaml, sqlalchemy
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: iceberg_conformance/cli.py, iceberg_conformance/__init__.py, iceberg_conformance/backend/__init__.py, iceberg_conformance/backend/canonical.py

## Setup and usage

- Installation: See INSTALL.md for setup instructions, including the Java version PySpark requires.

## Limitations and caveats

- Known Limitations: **Types Spark cannot express**:
- Known Limitations: Spark SQL has no TIME, UUID or fixed-length binary type, so the PySpark backend
- Known Limitations: cannot declare those columns in the DDL it generates. It rejects time, uuid
- Known Limitations: and fixed(L) rather than substituting another type, so a run covering them
- Known Limitations: reports those tables as failures and generates the rest.
- Known Limitations: --minimal restricts a run to the types every backend can write, so it covers
- Known Limitations: none of the three. For coverage of them, use build-shapes for fixed(L), and a
- Known Limitations: non-Spark backend (PyIceberg or Polars) for time and uuid.

## Evidence and provenance

- README: https://github.com/awslabs/conformance-tests-apache-iceberg/blob/main/README.md
- README SHA: df1cf6616fab34232c6f97baeeb442a712efaa9c
- Manifests: pyproject.toml
- Sampled source files: iceberg_conformance/cli.py, iceberg_conformance/__init__.py, iceberg_conformance/backend/__init__.py, iceberg_conformance/backend/canonical.py
- Git tree state: captured
- Evidence fingerprint: ee175e6303a24afdb5822d7a7a1384a585cc52959c63d0e248070e8456554abf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
