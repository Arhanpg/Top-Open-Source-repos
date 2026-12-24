# dotnet/vscode-dotnet-runtime

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/vscode-dotnet-runtime
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:25:38+00:00

## Project purpose

This repo contains two VS Code extensions, vscode-dotnet-runtime and vscode-dotnet-sdk. The vscode-dotnet-runtime can be used to install the .NET runtime and is meant to be leveraged by other extensions which depend on the runtime. The vscode-dotnet-sdk is a special install for internal features and not designed to be used by other extensions because it will conflict with existing SDK installations on the users machine.

## Why this project is used

VSCode Extension for Installing .NET via VS Code

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, PowerShell, Python, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/compat, @types/chai, @types/chai-as-promised, @types/lodash, @types/mocha, @types/node, @types/semver, @types/shelljs, @types/source-map-support, @types/vscode, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vscode/extension-telemetry, @vscode/sudo-prompt, @vscode/test-electron, @vscode/vsce, axios, axios-cache-interceptor, axios-retry, chai, chai-as-promised, copy-webpack-plugin, copyfiles, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-jsdoc, get-proxy-settings, globals, https-proxy-agent, lodash, mocha, node-cache, open, rimraf, run-script-os, semver, shelljs, source-map-support, ts-loader, tslib, tslint, typescript, typescript-eslint, vscode-dotnet-runtime, vscode-dotnet-runtime-library, vscode-dotnet-sdk, webpack, webpack-cli, webpack-permissions-plugin
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: vscode-dotnet-runtime-library/src/index.ts, sample/src/extension.ts, vscode-dotnet-runtime-extension/src/DotnetCoreAcquisitionId.ts, vscode-dotnet-runtime-extension/src/ErrorMessageUtilities.ts

## Setup and usage

- .NET Runtime and SDK Installation Tools: This repo contains two VS Code extensions, vscode-dotnet-runtime and vscode-dotnet-sdk. The vscode-dotnet-runtime can be used to install the .NET runtime and is meant to be leveraged by other extensions which depend on the runtime. The vscode-dotnet-sdk is a special install for internal features and not designed to be used by other extensions becau

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/vscode-dotnet-runtime/blob/main/README.md
- README SHA: 438daee2d45cce824de8c9adfe674a0c87b2bc7d
- Manifests: package.json, sample/package.json, vscode-dotnet-runtime-extension/package.json, vscode-dotnet-runtime-library/package.json, vscode-dotnet-sdk-extension/package.json
- Sampled source files: vscode-dotnet-runtime-library/src/index.ts, sample/src/extension.ts, vscode-dotnet-runtime-extension/src/DotnetCoreAcquisitionId.ts, vscode-dotnet-runtime-extension/src/ErrorMessageUtilities.ts
- Git tree state: captured
- Evidence fingerprint: 3ad3665a064b76be7a0a3b07d569172a1425be08f6eab143980107f054e52a0d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
