# Tencent/game-log-sdk-csharp

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/game-log-sdk-csharp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:32:01+00:00

## Project purpose

High-performance game server remote logging SDK for .NET, providing asynchronous, batched log delivery to TGLog infrastructure.

## Why this project is used

High-performance game server remote logging SDK for .NET, providing asynchronous, batched log delivery to TGLog infrastructure.

## Core features

- **High Performance** - Lock-free MPSC queue, non-blocking I/O, message batching: **High Performance** - Lock-free MPSC queue, non-blocking I/O, message batching
  - Evidence: README.md#Features
- **TCP / UDP** - Supports both transport protocols: **TCP / UDP** - Supports both transport protocols
  - Evidence: README.md#Features
- **Async** - Fire-and-forget, callback, and async/await send modes: **Async** - Fire-and-forget, callback, and async/await send modes
  - Evidence: README.md#Features
- **Connection Pooling** - Automatic connection management with retry and backoff: **Connection Pooling** - Automatic connection management with retry and backoff
  - Evidence: README.md#Features
- **Prometheus Metrics** - Built-in observability (request counts, queue depth, connections, etc.): **Prometheus Metrics** - Built-in observability (request counts, queue depth, connections, etc.)
  - Evidence: README.md#Features
- **Pluggable Logging** - Integrates with any ILoggerFactory (Serilog, NLog, MEL, etc.): **Pluggable Logging** - Integrates with any ILoggerFactory (Serilog, NLog, MEL, etc.)
  - Evidence: README.md#Features

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/TglogSdk/Backoff.cs, src/TglogSdk/BatchBuffer.cs, src/TglogSdk/EndpointManager.cs, src/TglogSdk/LockFreeQueue.cs

## Setup and usage

- Basic Usage: var config = TglogConfig.CreateTcp("server-host", 20001)
- Basic Usage: .SetBatchingMaxMessages(50)
- Basic Usage: .SetBatchingMaxDelayMs(10);
- Basic Usage: // Create client and send
- Basic Usage: using var client = new TglogClient(config);
- Basic Usage: client.Send("login|1001|player_abc|success\n");
- Basic Usage: client.Send("purchase|1001|sword|100\n", (payload, ex) =>
- Basic Usage: if (ex != null) Console.WriteLine($"Failed: {ex.Message}");

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/game-log-sdk-csharp/blob/main/README.md
- README SHA: cfe44296edb598166b3c2414dc05dafe4fffa867
- Manifests: none
- Sampled source files: src/TglogSdk/Backoff.cs, src/TglogSdk/BatchBuffer.cs, src/TglogSdk/EndpointManager.cs, src/TglogSdk/LockFreeQueue.cs
- Git tree state: captured
- Evidence fingerprint: 84c5caad4bbe1428a4411888c5c56282ba998ffaff1631ed0a77394ed653a9b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
