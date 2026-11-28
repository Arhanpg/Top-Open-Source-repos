# dotnet/Nerdbank.Streams

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/Nerdbank.Streams
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:13:45+00:00

## Project purpose

*Enhanced streams for communication in-proc or across the Internet.*

## Why this project is used

Specialized .NET Streams and pipes for full duplex in-proc communication, web sockets, and multiplexing

## Core features

- SimplexStream is meant to allow two parties to communicate *one direction*.: SimplexStream is meant to allow two parties to communicate *one direction*.
  - Evidence: README.md#Features
- FullDuplexStream creates a pair of bidirectional streams for: FullDuplexStream creates a pair of bidirectional streams for
  - Evidence: README.md#Features
- MultiplexingStream allows you to split any bidirectional: MultiplexingStream allows you to split any bidirectional
  - Evidence: README.md#Features
- AsStream() wraps a WebSocket, System.IO.Pipelines.PipeReader,: AsStream() wraps a WebSocket, System.IO.Pipelines.PipeReader,
  - Evidence: README.md#Features
- UsePipe() enables reading from: UsePipe() enables reading from
  - Evidence: README.md#Features
- Stream.ReadSlice(long) creates a sub-stream that ends after: Stream.ReadSlice(long) creates a sub-stream that ends after
  - Evidence: README.md#Features
- PipeReader.ReadSlice(long) creates a sub-PipeReader that ends after: PipeReader.ReadSlice(long) creates a sub-PipeReader that ends after
  - Evidence: README.md#Features
- MonitoringStream wraps another Stream and raises events for: MonitoringStream wraps another Stream and raises events for
  - Evidence: README.md#Features
- WriteSubstream and ReadSubstream allow you to serialize data of: WriteSubstream and ReadSubstream allow you to serialize data of
  - Evidence: README.md#Features
- Sequence is a builder for ReadOnlySequence .: Sequence is a builder for ReadOnlySequence .
  - Evidence: README.md#Features
- PrefixingBufferWriter wraps another IBufferWriter: PrefixingBufferWriter wraps another IBufferWriter
  - Evidence: README.md#Features
- BufferTextWriter is a TextWriter-derived type that can: BufferTextWriter is a TextWriter-derived type that can
  - Evidence: README.md#Features
- SequenceTextReader is a TextReader-derived type that can: SequenceTextReader is a TextReader-derived type that can
  - Evidence: README.md#Features
- DuplexPipe is a trivial implementation of IDuplexPipe.: DuplexPipe is a trivial implementation of IDuplexPipe.
  - Evidence: README.md#Features
- Stream.ReadBlockAsync guarantees to fill the supplied buffer except under certain documented conditions, instead of the regular ReadAsync guarantee of supplying: Stream.ReadBlockAsync guarantees to fill the supplied buffer except under certain documented conditions, instead of the regular ReadAsync guarantee of supplying at least 1 byte.
  - Evidence: README.md#Features

## Technology stack

- Languages: C#, TypeScript, Rust, PowerShell, Dockerfile, JavaScript, Batchfile, Visual Basic .NET
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/gulp, @types/jest, @types/msgpack-lite, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @typescript/native, await-semaphore, cancellationtoken, caught, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-jsx-a11y, eslint-plugin-prettier, gulp, gulp-typescript, jest, jshint, mkdirp, msgpack-lite, nerdbank-gitversioning, path, prettier, rand, rmp, tokio, ts-jest, ts-node, typescript, vscode-jsonrpc
- Build/package tools: Cargo manifest, Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/nerdbank-streams-rs/src/lib.rs, src/nerdbank-streams/src/index.ts, src/AssemblyInfo.cs, src/nerdbank-streams-rs/src/channel.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/Nerdbank.Streams/blob/main/README.md
- README SHA: c805654a471373d384c5e42d5d2f3a0cea610cc3
- Manifests: .devcontainer/Dockerfile, src/nerdbank-streams-rs/Cargo.toml, src/nerdbank-streams/package.json
- Sampled source files: src/nerdbank-streams-rs/src/lib.rs, src/nerdbank-streams/src/index.ts, src/AssemblyInfo.cs, src/nerdbank-streams-rs/src/channel.rs
- Git tree state: captured
- Evidence fingerprint: ca6e13c5b73ebb4567c7c7436bf5e516583b6eb3db39dd47540c74e6a240053b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
