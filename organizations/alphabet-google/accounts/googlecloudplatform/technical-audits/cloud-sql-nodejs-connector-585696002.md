# GoogleCloudPlatform/cloud-sql-nodejs-connector

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-sql-nodejs-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:21:26+00:00

## Project purpose

[ci-badge]: https://github.com/GoogleCloudPlatform/cloud-sql-nodejs-connector/actions/workflows/tests.yml/badge.svg?event=push [ci-build]: https://github.com/GoogleCloudPlatform/cloud-sql-nodejs-connector/actions/workflows/tests.yml?query=event%3Apush+branch%3Amain [npm-badge]: https://img.shields.io/npm/v/@google-cloud/cloud-sql-connector [npm-docs]: https://www.npmjs.com/package/@google-cloud/cloud-sql-connector [npm-downloads]: https://img.shields.io/npm/dm/@google-cloud/cloud-sql-connector

## Why this project is used

A JavaScript library for connecting securely to your Cloud SQL instances

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/cloud-sql-connector, @google-cloud/sql, @googleapis/sqladmin, @grpc/grpc-js, @grpc/proto-loader, @prisma/client, @sequelize/core, @sequelize/mssql, @sequelize/mysql, @sequelize/postgres, @types/node, @types/pg, @typescript-eslint/eslint-plugin, eslint-plugin-prettier, express, express-rate-limit, gaxios, google-auth-library, gts, knex, mssql, mysql2, nock, p-throttle, pg, prisma, tap, tedious, typeorm, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/auth-types.ts, src/cloud-sql-instance.ts, src/connector.ts

## Setup and usage

- Installation: You can install the library using npm install:
- Installation: npm install @google-cloud/cloud-sql-connector
- Usage: The connector package is meant to be used alongside a database driver, in the
- Usage: following examples you can see how to create a new connector and get valid
- Usage: options that can then be used when starting a new connection.
- Usage: For even more examples, check the examples/ folder.

## Limitations and caveats

- Backwards compatibility: Hybrid post-quantum key exchange is backwards-compatible:
- Backwards compatibility: - When running on OpenSSL 3.5+, node:tls advertises both hybrid
- Backwards compatibility: (X25519MLKEM768) and classical (X25519, P-256, etc.) groups in the TLS
- Backwards compatibility: 1.3 ClientHello. If a Cloud SQL instance only offers classical groups, the
- Backwards compatibility: TLS handshake automatically falls back to classical X25519 (or P-256)
- Backwards compatibility: - Applications running on older Node.js patch releases with OpenSSL < 3.5.0
- Backwards compatibility: continue to connect over TLS 1.3 using classical key exchange.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-sql-nodejs-connector/blob/main/README.md
- README SHA: e64b8c05976326d2b7048751ffd9d761349b4167
- Manifests: package.json, examples/cloudrun/knex/mysql2/Dockerfile, examples/cloudrun/knex/mysql2/package.json, examples/cloudrun/knex/pg/Dockerfile, examples/cloudrun/knex/pg/package.json, examples/cloudrun/knex/tedious/Dockerfile
- Sampled source files: src/index.ts, src/auth-types.ts, src/cloud-sql-instance.ts, src/connector.ts
- Git tree state: captured
- Evidence fingerprint: f1a72598dde8993544f1697ef3dc19135510dc53a6cc80d299bcd2363a920afe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
