# awslabs/aurora-dsql-php-pdo-pgsql

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aurora-dsql-php-pdo-pgsql
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:34:17+00:00

## Project purpose

A PHP connector for Amazon Aurora DSQL that wraps PDO_PGSQL with automatic IAM authentication, SSL enforcement (sslmode=verify-full), and built-in OCC retry with exponential backoff. The connector handles token generation and connection configuration so you can focus on your application logic.

## Why this project is used

A PHP connector for Amazon Aurora DSQL that wraps PDO_PGSQL with automatic IAM authentication, SSL enforcement (sslmode=verify-full), and built-in OCC retry with exponential backoff. The connector handles token generation and connection configuration so you can focus on your application logic.

## Core features

- Automatic IAM token generation via AWS SDK for PHP: Automatic IAM token generation via AWS SDK for PHP
  - Evidence: README.md#Features
- SSL always enabled with verify-full mode and direct TLS negotiation (libpq 17+): SSL always enabled with verify-full mode and direct TLS negotiation (libpq 17+)
  - Evidence: README.md#Features
- Flexible host configuration (full endpoint or cluster ID): Flexible host configuration (full endpoint or cluster ID)
  - Evidence: README.md#Features
- Region auto-detection from endpoint hostname: Region auto-detection from endpoint hostname
  - Evidence: README.md#Features
- Support for AWS profiles and custom credentials providers: Support for AWS profiles and custom credentials providers
  - Evidence: README.md#Features
- OCC retry with exponential backoff and jitter: OCC retry with exponential backoff and jitter
  - Evidence: README.md#Features
- PSR-3 compatible logging for retry diagnostics: PSR-3 compatible logging for retry diagnostics
  - Evidence: README.md#Features
- Connection string (postgres://) parsing support: Connection string (postgres://) parsing support
  - Evidence: README.md#Features
- PDO attribute overrides for full control over connection behavior: PDO attribute overrides for full control over connection behavior
  - Evidence: README.md#Features

## Technology stack

- Languages: PHP
- Frameworks/libraries: Unknown / not established
- Dependency names: aws/aws-sdk-php, awslabs/aurora-dsql-pdo-pgsql, ext-pdo_pgsql, phpunit/phpunit, psr/log
- Build/package tools: Composer manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: example/src/alternatives/manual_token/manual_token.php, example/src/example_preferred.php, src/AuroraDsql.php, src/DsqlConfig.php

## Setup and usage

- Installation: composer require awslabs/aurora-dsql-pdo-pgsql
- Quick Start: require_once 'vendor/autoload.php';
- Quick Start: use Aws\AuroraDsql\PdoPgsql\AuroraDsql;
- Quick Start: use Aws\AuroraDsql\PdoPgsql\DsqlConfig;
- Quick Start: $config = new DsqlConfig(
- Quick Start: host: 'your-cluster.dsql.us-east-1.on.aws',
- Quick Start: $pdo = AuroraDsql::connect($config);
- Quick Start: // Simple read — $pdo is a \PDO, use it normally

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aurora-dsql-php-pdo-pgsql/blob/main/README.md
- README SHA: 69f987d938d02b15aef21082de9ba6120b025c75
- Manifests: composer.json, example/composer.json
- Sampled source files: example/src/alternatives/manual_token/manual_token.php, example/src/example_preferred.php, src/AuroraDsql.php, src/DsqlConfig.php
- Git tree state: captured
- Evidence fingerprint: 9a4acb79c64f7336e1acbbf1e8212de2c39ee3ca3d0aa808a404d96ec85b51db

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
