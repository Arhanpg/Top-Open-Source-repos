# Azure/CosmosDBShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/CosmosDBShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:04:03+00:00

## Project purpose

﻿# Azure Cosmos DB Shell

## Why this project is used

Azure Cosmos DB Shell is a powerful command-line interface for Azure Cosmos DB that enables you to interact with your databases using intuitive bash-like commands. It features optional MCP (Model Context Protocol) server support for AI-powered automation.

## Core features

- Connect via Entra ID, connection string, or Azure CLI/Developer tools: Connect via Entra ID, connection string, or Azure CLI/Developer tools
  - Evidence: README.md#Features
- Navigate with ls and cd (Account -> Databases -> Containers -> Items): Navigate with ls and cd (Account -> Databases -> Containers -> Items)
  - Evidence: README.md#Features
- Inspect the current location with pwd: Inspect the current location with pwd
  - Evidence: README.md#Features
- Inspect the connected identity with whoami, and probe data-plane access with can-i (both support --format table/json/csv): Inspect the connected identity with whoami, and probe data-plane access with can-i (both support --format table/json/csv)
  - Evidence: README.md#Features
- Diagnose environment and connectivity with read-only doctor checks, versioned JSON reports, and optional query and ARM probes; use doctor who for known identity: Diagnose environment and connectivity with read-only doctor checks, versioned JSON reports, and optional query and ARM probes; use doctor who for known identity and access context (troubleshooting)
  - Evidence: README.md#Features
- Create, query, replace, patch, delete: mkdb, mkcon, mkitem, query, replace, patch, rm: Create, query, replace, patch, delete: mkdb, mkcon, mkitem, query, replace, patch, rm
  - Evidence: README.md#Features
- Point-read typed, undefined, or hierarchical keys with print : 680 is numeric, '"680"' is a string, '{}' is an undefined key, and '[1001,{}]' is hierarchical (d: Point-read typed, undefined, or hierarchical keys with print : 680 is numeric, '"680"' is a string, '{}' is an undefined key, and '[1001,{}]' is hierarchical (docs).
  - Evidence: README.md#Features
- Create databases and containers on serverless accounts with mkdb and mkcon without specifying --scale or --ru (command details): Create databases and containers on serverless accounts with mkdb and mkcon without specifying --scale or --ru (command details)
  - Evidence: README.md#Features
- Delete a single item safely with rm --key=id --partition-key= --etag= : point operations scoped to one logical partition, with server-enforced ETag checks (docs: Delete a single item safely with rm --key=id --partition-key= --etag= : point operations scoped to one logical partition, with server-enforced ETag checks (docs)
  - Evidence: README.md#Features
- Inspect a query's execution plan and index usage with query " " --explain: Inspect a query's execution plan and index usage with query " " --explain
  - Evidence: README.md#Features
- Atomic multi-operation transactions on a single partition key: batch: Atomic multi-operation transactions on a single partition key: batch
  - Evidence: README.md#Features
- Non-transactional bulk writes across partitions, using the same operation JSON and run/begin/add/execute workflow as batch, plus bulk patch --where and bulk del: Non-transactional bulk writes across partitions, using the same operation JSON and run/begin/add/execute workflow as batch, plus bulk patch --where and bulk delete --where for query-driven migrations, bounded concurrency, dry-run, saved plans, and integrity-checked resumable journals. Stateful jobs are capped at 10,000 operations and 64 MiB of canonical JSON; use streamed bulk run for larger jobs. Journaled stateful jobs cannot be extended after execution records outcomes. Use replace, not upser
  - Evidence: README.md#Features
- Bulk roundtrip with import / export using JSON array files compatible with the Azure Databases extension for VS Code, plus CSV import/export selected by a .csv : Bulk roundtrip with import / export using JSON array files compatible with the Azure Databases extension for VS Code, plus CSV import/export selected by a .csv file name (CSV import coerces values to strings; --partition-key nests a CSV column under a nested partition key path). Import automatically detects single JSON objects and sequences of JSON objects, including JSON Lines and multiple objects on one line. --format controls the command-result presentation, not the file contents.
  - Evidence: README.md#Features
- Manage container indexing policies with index (show, add, remove, set): Manage container indexing policies with index (show, add, remove, set)
  - Evidence: README.md#Features
- Inspect container/database/account configuration and usage statistics with info (partition key, throughput, policies, indexing policy summary, document count, s: Inspect container/database/account configuration and usage statistics with info (partition key, throughput, policies, indexing policy summary, document count, storage size, regions; --partitions and --detailed for distribution analysis)
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, HTML, Fluent, Python, PowerShell, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: jsonschema, psutil, pytest
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: CosmosDBShell.Analyzer/DirectConsoleOutputAnalyzer.cs, CosmosDBShell.Analyzer/EmptyCatchClauseAnalyzer.cs, CosmosDBShell.Analyzer/GlobalSuppressions.cs, CosmosDBShell.Analyzer/WriteLineAnalyzer.cs

## Setup and usage

- Quick Start: **Requirements:** .NET SDK 10.0+.
- Quick Start: The .NET runtime alone is not enough for the commands below. dotnet run and dotnet tool install are SDK commands. To verify the SDK is installed, run dotnet --list-sdks.
- Quick Start: In Linux containers without ICU, the shell also supports .NET globalization-invariant mode and falls back to its bundled English messages.
- Quick Start: dotnet run --project CosmosDBShell
- Quick Start: connect "AccountEndpoint=...;AccountKey=..."
- Quick Start: query "SELECT * FROM c"
- Quick Start: Cosmos DB SDK requests identify the shell as CosmosDBShell/ in the user agent, using the version reported by the version command.
- Quick Start: Automatic emulator authentication and certificate-validation bypass apply only

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/CosmosDBShell/blob/main/README.md
- README SHA: 2787b9dd174314e4474b9ede6d3cf9b296ad89d7
- Manifests: tests/cli-contracts/requirements.txt
- Sampled source files: CosmosDBShell.Analyzer/DirectConsoleOutputAnalyzer.cs, CosmosDBShell.Analyzer/EmptyCatchClauseAnalyzer.cs, CosmosDBShell.Analyzer/GlobalSuppressions.cs, CosmosDBShell.Analyzer/WriteLineAnalyzer.cs
- Git tree state: captured
- Evidence fingerprint: 95dca98e413e1485168a1626bd6a221a3b102e91aa22d61c134e27244ddcac5e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
