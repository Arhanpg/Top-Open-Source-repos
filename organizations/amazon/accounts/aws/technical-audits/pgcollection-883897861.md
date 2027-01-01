# aws/pgcollection

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/pgcollection
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:40:36+00:00

## Project purpose

pgcollection is a PostgreSQL extension that provides associative array data types for use in PL/pgSQL. It is modeled after Oracle PL/SQL Associative Arrays (TABLE OF ... INDEX BY), supporting the same core operations, though there are behavioral differences to be aware of when migrating.

## Why this project is used

A PostgreSQL extension to add a collection data type

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, PLpgSQL, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/collection.c, src/collection_common.c, src/collection_io.c, src/collection_parse.c

## Setup and usage

- Installation: Requires PostgreSQL 14 or later.
- Installation: git clone https://github.com/aws/pgcollection.git
- Installation: Then in each database:
- Installation: CREATE EXTENSION collection;

## Limitations and caveats

- Security: See CONTRIBUTING.md for more information.

## Evidence and provenance

- README: https://github.com/aws/pgcollection/blob/main/README.md
- README SHA: 7cbf98b6674a0ec93678d8d68dc5e27164d32120
- Manifests: Makefile
- Sampled source files: src/collection.c, src/collection_common.c, src/collection_io.c, src/collection_parse.c
- Git tree state: captured
- Evidence fingerprint: 58438fe73cf45c9ee29375cb1ca281362c599eb1d13b429098e45364de2ee8cc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
