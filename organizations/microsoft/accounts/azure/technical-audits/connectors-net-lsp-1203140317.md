# Azure/Connectors-NET-LSP

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Connectors-NET-LSP
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:51:12+00:00

## Project purpose

A Language Server Protocol (LSP) server and VS Code extension that provides intelligent code assistance for Azure Connectors SDK development. Built with OmniSharp.Extensions.LanguageServer and Roslyn for comprehensive C# code analysis.

## Why this project is used

Language Server Protocol (LSP) server and VS Code extension for Azure Connectors .NET SDK - provides IntelliSense, hover info, and live API Hub lookups for connector development.

## Core features

- **Document Sync**: Real-time document tracking via thread-safe in-memory BufferManager: **Document Sync**: Real-time document tracking via thread-safe in-memory BufferManager
  - Evidence: README.md#Features
- **Intelligent Hover**: Rich hover information with method signatures, documentation, and SDK-specific guidance following LSP standards: **Intelligent Hover**: Rich hover information with method signatures, documentation, and SDK-specific guidance following LSP standards
  - Evidence: README.md#Features
- **CodeLens Integration**: Configurable code lenses for SDK methods with quick access to documentation and connection creation (command names set via initializat: **CodeLens Integration**: Configurable code lenses for SDK methods with quick access to documentation and connection creation (command names set via initializationOptions)
  - Evidence: README.md#Features
- **Completion**: Context-aware completions with dynamic value suggestions for connector operations: **Completion**: Context-aware completions with dynamic value suggestions for connector operations
  - Evidence: README.md#Features
- **SDK Assembly Analysis**: Automatic indexing and analysis of Connectors SDK assemblies from .nupkg packages, plus Roslyn-based analysis of project code and its: **SDK Assembly Analysis**: Automatic indexing and analysis of Connectors SDK assemblies from .nupkg packages, plus Roslyn-based analysis of project code and its references (including DirectClient usage)
  - Evidence: README.md#Features
- **Connection Management**: Unified connection model supporting both managed API connections (connections.json) and DirectClient connections (local.settings.json: **Connection Management**: Unified connection model supporting both managed API connections (connections.json) and DirectClient connections (local.settings.json), with runtime updates via LSP notifications
  - Evidence: README.md#Features
- **VS Code Extension**: Bundled extension that discovers SDK packages, watches connection files for changes, and merges connections from multiple sources: **VS Code Extension**: Bundled extension that discovers SDK packages, watches connection files for changes, and merges connections from multiple sources
  - Evidence: README.md#Features
- **LSP Compliance**: Full compliance with Language Server Protocol standards for broad editor compatibility: **LSP Compliance**: Full compliance with Language Server Protocol standards for broad editor compatibility
  - Evidence: README.md#Features
- **Text Document Sync**: Full document synchronization (TextDocumentSyncKind.Full): **Text Document Sync**: Full document synchronization (TextDocumentSyncKind.Full)
  - Evidence: README.md#LSP Capabilities
- **Hover Provider**: Context-aware hover information with SDK documentation: **Hover Provider**: Context-aware hover information with SDK documentation
  - Evidence: README.md#LSP Capabilities
- **Code Lens Provider**: Configurable code lenses with editor-specified command names: **Code Lens Provider**: Configurable code lenses with editor-specified command names
  - Evidence: README.md#LSP Capabilities
- **Completion Provider**: SDK-aware completions with dynamic value resolution: **Completion Provider**: SDK-aware completions with dynamic value resolution
  - Evidence: README.md#LSP Capabilities
- **Custom Notifications**: Runtime connection updates via custom/updateConnections: **Custom Notifications**: Runtime connection updates via custom/updateConnections
  - Evidence: README.md#LSP Capabilities

## Technology stack

- Languages: C#, TypeScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, @types/vscode, @vscode/vsce, typescript, vscode-languageclient
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Server/BufferManager.cs, Server/Diagnostics/DiagnosticCodes.cs, Server/Diagnostics/DiagnosticPublisher.cs, Server/Diagnostics/IDiagnosticValidator.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Build for current platform (outputs to ../LSPServer): dotnet msbuild Server/SdkLspServer.csproj -t:PublishCurrentPlatform
- Or build for a specific platform: dotnet msbuild Server/SdkLspServer.csproj -t:PublishWindows # ../LSPServer-win
- Or build for a specific platform: dotnet msbuild Server/SdkLspServer.csproj -t:PublishMacOS # ../LSPServer-mac
- Or build for a specific platform: dotnet msbuild Server/SdkLspServer.csproj -t:PublishLinux # ../LSPServer-linux
- Or build for a specific platform: This creates a standalone executable (e.g., SdkLspServer.exe on Windows, SdkLspServer on macOS/Linux) that:
- Or build for a specific platform: - Requires no .NET runtime installation
- Or build for a specific platform: - Bundles all dependencies in a single file
- Or build for a specific platform: - Can be distributed directly with the VS Code extension

## Evidence and provenance

- README: https://github.com/Azure/Connectors-NET-LSP/blob/main/README.md
- README SHA: 082e74ce24f2d6d1bca06cc3e526fbc5cbdcff4d
- Manifests: vscode-extension/package.json
- Sampled source files: Server/BufferManager.cs, Server/Diagnostics/DiagnosticCodes.cs, Server/Diagnostics/DiagnosticPublisher.cs, Server/Diagnostics/IDiagnosticValidator.cs
- Git tree state: captured
- Evidence fingerprint: d61c00d91975263ecf1951a77e9fa6bbf51944d93191a4581ac7fc0ae0c93704

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
