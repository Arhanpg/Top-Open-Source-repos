# Azure/APICenter-Portal-Starter

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/APICenter-Portal-Starter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:00:14+00:00

## Project purpose

Azure API Center is a service that helps you develop and maintain a structured inventory of your organization’s APIs. With API Center, you can track all of your APIs in a centralized location, regardless of their type, lifecycle stage, or deployment location. API Center enables API discovery, reuse, and governance empowering API Platform Teams.

## Why this project is used

Reference implementation of API Center portal for a web-based API discovery and consumption experience

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, SCSS, Bicep, PowerShell, Shell, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure/msal-browser, @eslint/compat, @eslint/eslintrc, @eslint/js, @fluentui/react-components, @stylistic/eslint-plugin, @tanstack/react-query, @testing-library/react, @types/lodash, @types/memoizee, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @vitejs/plugin-basic-ssl, api-docs-ui, classnames, client-oauth2, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-jsx-a11y, eslint-plugin-prettier, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-storybook, eventsource, graphql, jsdom, lodash, memoizee, openapi-types, prettier, qs, react, react-dom, react-markdown, react-router-dom, react-timeago, recoil, recoil-nexus, rehype-raw, rehype-sanitize, rehype-truncate, remark-gfm, sass-embedded, stylelint, stylelint-config-property-sort-order-smacss, stylelint-config-standard-scss, stylelint-order, typescript, util, uuid, vite, vite-tsconfig-paths, vitest, xml-formatter, yaml
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/components/ApiAuthForm/index.ts, src/components/ApiCard/index.ts, src/components/CodeSnippet/index.ts, src/components/ConnectBar/index.ts

## Setup and usage

- Quick Start: You have two options to deploy this self-hosted API Center Portal:
- Quick Start: - **Automated deployment** &ndash; Use the Azure developer CLI (azd) for one-step deployment of the portal app. This option is recommended for a streamlined deployment process.
- Quick Start: - **Manual deployment** &ndash; Follow step-by-step guidance to deploy the Azure Functions app and configure the event subscription. This option is recommended if you prefer to deploy and manage the resources manually.

## Limitations and caveats

- Limitations: For free SKU API Center instances, a maximum of 5 APIs will be displayed in the API Center portal regardless of how many APIs are in the API Center.
- Limitations: For standard SKU, there is no limit and all APIs will be displayed.

## Evidence and provenance

- README: https://github.com/Azure/APICenter-Portal-Starter/blob/main/README.md
- README SHA: 71f361678618899593f989ca04c9476a4df99e40
- Manifests: package.json
- Sampled source files: src/components/ApiAuthForm/index.ts, src/components/ApiCard/index.ts, src/components/CodeSnippet/index.ts, src/components/ConnectBar/index.ts
- Git tree state: captured
- Evidence fingerprint: 16f6518fdbab8fbe37560d3519e8edd93d16a1e9002360c026d2567db4ed5c6f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
