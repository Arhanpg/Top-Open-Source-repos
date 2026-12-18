# awslabs/arch-navigator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/arch-navigator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:45:32+00:00

## Project purpose

> **⚠️ Early Development Notice** > This project is in active development and may contain instabilities and security considerations. Exercise caution when using this tool, particularly in or around production environments.

## Why this project is used

Architecture Navigator is an open source desktop application that helps cloud builders navigate and understand their infrastructure. It provides a simple tree view of AWS resources and their relationships using existing APIs.

## Core features

- **Unified Resource View**: Navigate all your cloud resources in one place: **Unified Resource View**: Navigate all your cloud resources in one place
  - Evidence: README.md#Features
- **Relationship Mapping**: Automatically discover and visualize resource dependencies: **Relationship Mapping**: Automatically discover and visualize resource dependencies
  - Evidence: README.md#Features
- **Multi-Cloud Support**: Currently supports AWS with extensible architecture for other providers: **Multi-Cloud Support**: Currently supports AWS with extensible architecture for other providers
  - Evidence: README.md#Features
- **Desktop & Web**: Run as an Electron desktop app or in your browser: **Desktop & Web**: Run as an Electron desktop app or in your browser
  - Evidence: README.md#Features
- **Credential Management**: Secure credential handling with automatic CLI integration: **Credential Management**: Secure credential handling with automatic CLI integration
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @arch-navigator/api, @arch-navigator/tool, @arch-navigator/ui, @awesome.me/webawesome, @aws-sdk/client-cloudcontrol, @aws-sdk/client-cloudformation, @aws-sdk/client-sso, @aws-sdk/client-sts, @aws-sdk/core, @aws-sdk/credential-provider-env, @aws-sdk/credential-provider-http, @aws-sdk/credential-provider-ini, @aws-sdk/credential-provider-node, @aws-sdk/credential-provider-process, @aws-sdk/credential-provider-sso, @aws-sdk/credential-provider-web-identity, @aws-sdk/nested-clients, @aws-sdk/token-providers, @aws-sdk/types, @biomejs/biome, @electron-forge/cli, @electron-forge/maker-deb, @electron-forge/maker-rpm, @electron-forge/maker-squirrel, @electron-forge/maker-zip, @electron-forge/plugin-vite, @electron/osx-sign, @smithy/abort-controller, @smithy/config-resolver, @smithy/core, @smithy/credential-provider-imds, @smithy/fetch-http-handler, @smithy/hash-node, @smithy/invalid-dependency, @smithy/is-array-buffer, @smithy/middleware-content-length, @smithy/middleware-endpoint, @smithy/middleware-retry, @smithy/middleware-serde, @smithy/middleware-stack, @smithy/node-config-provider, @smithy/node-http-handler, @smithy/property-provider, @smithy/protocol-http, @smithy/querystring-builder, @smithy/querystring-parser, @smithy/service-error-classification, @smithy/shared-ini-file-loader, @smithy/signature-v4, @smithy/smithy-client, @smithy/types, @smithy/url-parser, @smithy/util-base64, @smithy/util-body-length-browser, @smithy/util-body-length-node, @smithy/util-buffer-from, @smithy/util-config-provider, @smithy/util-defaults-mode-browser, @smithy/util-defaults-mode-node, @smithy/util-endpoints, @smithy/util-hex-encoding, @smithy/util-middleware, @smithy/util-retry, @smithy/util-stream, @smithy/util-uri-escape, @smithy/util-utf8, @smithy/util-waiter, @smithy/uuid, @tailwindcss/vite, @types/lodash-es, @types/node, clsx, electron, lodash-es, lucide-solid, solid-js, storybook, storybook-solidjs-vite, tailwindcss, turbo, typescript, vite, vite-plugin-solid, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/api/src/actions/resource/index.ts, packages/api/src/index.ts, packages/tool/src/index.ts, packages/ui/src/components/icons/index.ts

## Setup and usage

- Quick Start: > ⚡ **NB:** These usage patterns will evolve quickly as the project matures.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/arch-navigator/blob/main/README.md
- README SHA: 3d23b1d68367c3412376c7d7fa02dfc0eac538f0
- Manifests: package.json, apps/electron/package.json, apps/web/package.json, packages/api/package.json, packages/tool/package.json, packages/ui/package.json
- Sampled source files: packages/api/src/actions/resource/index.ts, packages/api/src/index.ts, packages/tool/src/index.ts, packages/ui/src/components/icons/index.ts
- Git tree state: captured
- Evidence fingerprint: 6fc024ed3537acffe51b76f341f4154fa0be59111647a437ab51ead69ee868b3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
