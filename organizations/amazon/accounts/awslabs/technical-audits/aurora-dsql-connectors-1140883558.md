# awslabs/aurora-dsql-connectors

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aurora-dsql-connectors
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:07:16+00:00

## Project purpose

This monorepo contains database driver connectors for Amazon Aurora DSQL, AWS's distributed SQL database.

## Why this project is used

This monorepo contains database driver connectors for Amazon Aurora DSQL, AWS's distributed SQL database.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, TypeScript, Python, Go, Rust, JavaScript, C#, PHP, Ruby, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @arethetypeswrong/core, @aws-sdk/credential-providers, @aws-sdk/dsql-signer, @aws-sdk/types, @eslint/js, @jest/globals, @smithy/types, @tony.ganchev/eslint-plugin-header, @types/jest, @types/node, @types/pg, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, async-mutex, aws/aws-sdk-php, boto3, depcheck, eslint, eslint-plugin-import-x, ext-pdo_pgsql, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/dsql/auth, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/jackc/pgpassfile, github.com/jackc/pgservicefile, github.com/jackc/pgx/v5, github.com/jackc/puddle/v2, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/sync, golang.org/x/text, jest, pg, pg-connection-string, phpunit/phpunit, postgres, psr/log, publint, ts-jest, tsdown, tsx, typescript
- Build/package tools: Gradle Kotlin build file, Composer manifest, Go module manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: node/node-postgres/src/index.ts, node/postgres-js/src/index.ts, rust/sqlx/src/lib.rs, dotnet/npgsql/example/src/alternatives/ManualToken/ManualTokenExample.cs

## Setup and usage

- Installation: Each connector is published as an independent package. Install the one you need:

## Limitations and caveats

- Security: See SECURITY.md for information on reporting security issues.

## Evidence and provenance

- README: https://github.com/awslabs/aurora-dsql-connectors/blob/main/README.md
- README SHA: d8f4487b4c6b676f475c42259c4f8846ac8785a8
- Manifests: go/pgx/go.mod, java/jdbc/build.gradle.kts, node/node-postgres/package.json, node/postgres-js/package.json, php/pdo_pgsql/composer.json, python/connector/pyproject.toml
- Sampled source files: node/node-postgres/src/index.ts, node/postgres-js/src/index.ts, rust/sqlx/src/lib.rs, dotnet/npgsql/example/src/alternatives/ManualToken/ManualTokenExample.cs
- Git tree state: captured
- Evidence fingerprint: 0f564d5d365613d32d8c20062a56be7c8e4d43156234736bcefe320298da95ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
