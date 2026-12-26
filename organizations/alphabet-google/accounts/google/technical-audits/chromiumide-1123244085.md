# google/chromiumide

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/chromiumide
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:09:27+00:00

## Project purpose

This VSCode extension is designed to make Chromium/ChromiumOS development easier and faster by anchoring core tools in one place, and making them discoverable and easy to use.

## Why this project is used

Chromium(OS) Development in Visual Studio Code

## Core features

- Autocompletion, x-ref searching, and symbol definition for C++: Autocompletion, x-ref searching, and symbol definition for C++
  - Evidence: README.md#Features
- Linting (C++, Python, Shell, GN): Linting (C++, Python, Shell, GN)
  - Evidence: README.md#Features
- Device management (SSH, VNC): Device management (SSH, VNC)
  - Evidence: README.md#Features
- Boards and packages viewer: Boards and packages viewer
  - Evidence: README.md#Features
- Code Search integration: Code Search integration
  - Evidence: README.md#Features
- Integrated short links support (Click to open): Integrated short links support (Click to open)
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript, Shell, Python, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: example-project, gson, hamcrest-all, javac-services, jmh-core, jmh-generator-annprocess, junit, maven-clean-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-deploy-plugin, maven-enforcer-plugin, maven-install-plugin, maven-jar-plugin, maven-resources-plugin, maven-site-plugin, maven-surefire-plugin, protobuf-java, vscode-languageserver, vscode-languageserver-textdocument, vscode-uri
- Build/package tools: npm-compatible manifest, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: server/ebuild_lsp/index.ts, shared/app/common/chromiumos/board_or_host/index.ts, shared/app/features/cros_format/index.ts, shared/app/features/lint/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/chromiumide/blob/main/README.md
- README SHA: 5aae381b9dc66c4858861aa004e94d971a27e15b
- Manifests: package.json, server/package.json, third_party/java-language-server/pom.xml, third_party/java-language-server/src/test/examples/maven-project/pom.xml
- Sampled source files: server/ebuild_lsp/index.ts, shared/app/common/chromiumos/board_or_host/index.ts, shared/app/features/cros_format/index.ts, shared/app/features/lint/index.ts
- Git tree state: captured
- Evidence fingerprint: 568cd424b6a889efb23aa313d79e0edbd371388566d9ccbeb16491182e53c9c8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
