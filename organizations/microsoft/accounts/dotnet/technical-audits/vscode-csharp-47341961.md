# dotnet/vscode-csharp

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/vscode-csharp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:22:10+00:00

## Project purpose

A Visual Studio Code extension that provides rich language support for C# and is shipped along with [C# Dev Kit][csdevkitextension]. Powered by a Language Server Protocol (LSP) server, this extension integrates with open source components like Roslyn and Razor to provide rich type information and a faster, more reliable C# experience.

## Why this project is used

Official C# support for Visual Studio Code

## Core features

- Refactoring: Edit your code with code fixes and refactorings: Refactoring: Edit your code with code fixes and refactorings
  - Evidence: README.md#Features
- Navigation: Explore and navigate your code with features like Go To Definition and Find All References: Navigation: Explore and navigate your code with features like Go To Definition and Find All References
  - Evidence: README.md#Features
- IntelliSense: Write code with auto-completion: IntelliSense: Write code with auto-completion
  - Evidence: README.md#Features
- Formatting and Linting: Format and lint your code: Formatting and Linting: Format and lint your code
  - Evidence: README.md#Features
- GitHub Copilot C# LSP .NET plugin: Automatic installation of .NET skills and C# language intelligence for Copilot, and how to uninstall: GitHub Copilot C# LSP .NET plugin: Automatic installation of .NET skills and C# language intelligence for Copilot, and how to uninstall
  - Evidence: README.md#Features
- Follow our C# tutorial with step-by-step instructions for building a simple app.: Follow our C# tutorial with step-by-step instructions for building a simple app.
  - Evidence: README.md#Features
- Check out the C# documentation on the VS Code site for general information about using the extension.: Check out the C# documentation on the VS Code site for general information about using the extension.
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, PowerShell, C#, HTML, JavaScript, CSS, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/activateRoslyn.ts, src/checkCSharpDevKitVersion.ts, src/checkDotNetRuntimeExtensionVersion.ts, src/checkSupportedPlatform.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/vscode-csharp/blob/main/README.md
- README SHA: 2b61a6d90ec06f4b2639c5070d13299e9bfa1fa8
- Manifests: package.json, .devcontainer/Dockerfile
- Sampled source files: src/activateRoslyn.ts, src/checkCSharpDevKitVersion.ts, src/checkDotNetRuntimeExtensionVersion.ts, src/checkSupportedPlatform.ts
- Git tree state: captured
- Evidence fingerprint: 2430c04583a33788af6988691b05a1101a0fff6fab878e258078c7adf08aa9a0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
