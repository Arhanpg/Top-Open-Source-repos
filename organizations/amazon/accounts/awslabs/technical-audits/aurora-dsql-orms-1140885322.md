# awslabs/aurora-dsql-orms

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aurora-dsql-orms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:20:09+00:00

## Project purpose

This monorepo contains ORM adapters for Amazon Aurora DSQL, AWS's distributed SQL database.

## Why this project is used

This monorepo contains ORM adapters for Amazon Aurora DSQL, AWS's distributed SQL database.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, CSS, Java, C#, HTML, SCSS, Makefile, PLpgSQL, JavaScript, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/dsql-signer, @aws/aurora-dsql-node-postgres-connector, @aws/dsql-lint, @babel/core, @babel/preset-env, @babel/preset-typescript, @types/jest, @types/node, @types/pg, aurora-dsql-python-connector, babel-jest, drizzle-kit, drizzle-orm, jest, pg, prettier, prisma, sqlalchemy, ts-jest, tsx, typescript
- Build/package tools: npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: node/drizzle/src/cli/index.ts, node/drizzle/src/index.ts, node/prisma/src/cli/index.ts, dotnet/ef-core/src/Amazon.AuroraDsql.EntityFrameworkCore/Extensions/DsqlDbContextOptionsExtensions.cs

## Setup and usage

- Installation: Each adapter is published as an independent package. Install the one you need:

## Limitations and caveats

- Security: See CONTRIBUTING.md for information on reporting security issues.

## Evidence and provenance

- README: https://github.com/awslabs/aurora-dsql-orms/blob/main/README.md
- README SHA: c915fbbf82681dc731d730d56d9aaacad3d2f81b
- Manifests: node/drizzle/package.json, node/prisma/package.json, python/django/pyproject.toml, python/django/setup.py, python/sqlalchemy/pyproject.toml, python/tortoise-orm/pyproject.toml
- Sampled source files: node/drizzle/src/cli/index.ts, node/drizzle/src/index.ts, node/prisma/src/cli/index.ts, dotnet/ef-core/src/Amazon.AuroraDsql.EntityFrameworkCore/Extensions/DsqlDbContextOptionsExtensions.cs
- Git tree state: captured
- Evidence fingerprint: ff5dc7a2259b4d7e370b7a6a1880065271a660a1b112f74b3cb200d84d1ace99

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
