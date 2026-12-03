---
repository: better-auth/better-auth
url: https://github.com/better-auth/better-auth
category: web-development
subcategory: authentication
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, root package.json, LICENSE.md and monorepo build/test scripts inspected
---

# better-auth/better-auth

**GitHub:** [https://github.com/better-auth/better-auth](https://github.com/better-auth/better-auth)  
**Category:** Web development / TypeScript authentication and authorization  
**Default branch:** `main`  
**Audit status:** Manual static review of the authentication framework, plugin positioning, TypeScript monorepo tooling and MIT license. No sample app, provider login or database adapter was configured.

## Technology stack

- **Language/runtime:** TypeScript and JavaScript (ES modules).
- **Monorepo tooling:** pnpm workspaces and Turborepo; root package pins pnpm 12.23.0.
- **Core distribution:** `better-auth` npm package, with package-specific modules under `packages/`.
- **Developer tooling:** Biome, TypeScript, Vitest, Changesets, Knip and E2E/integration test scripts.
- **Integration model:** Framework-agnostic server-side authentication/authorization library with plugins and database/provider adapters.
- **License:** MIT.

## Core features

- Provides authentication and authorization primitives for TypeScript applications.
- Offers an extensible plugin ecosystem for advanced requirements, including two-factor authentication and multi-tenant support as named in the README.
- Designed to be integrated into an application's existing backend and frontend rather than requiring a single hosted identity service.
- Uses a monorepo with package-level builds, tests, type checks and release automation.
- Includes a security-reporting path through GitHub Security Advisories.

## Why and how it is useful

Better Auth is useful for TypeScript/JavaScript web applications that need an application-owned authentication layer with extensible features. Its framework-agnostic approach can fit different backend environments, while the plugin architecture lets teams add advanced authentication/authorization capabilities as needed.

## Evidence and verification status

- [Upstream README](https://github.com/better-auth/better-auth/blob/main/README.md)
- [Root package.json](https://github.com/better-auth/better-auth/blob/main/package.json)
- [MIT LICENSE.md](https://github.com/better-auth/better-auth/blob/main/LICENSE.md)
- [Security policy](https://github.com/better-auth/better-auth/blob/main/SECURITY.md)
- Verified: framework purpose, named advanced features, pnpm/Turborepo monorepo scripts and MIT license.
- **Integration caveat:** Authentication security depends on correct cookie/session settings, origin checks, database/provider configuration, secret management and deployment controls. The library's feature list does not certify an application's auth configuration.
- **Compatibility caveat:** Root scripts use a current pnpm/Node/TypeScript toolchain. Use the requirements and migration guidance for the package release selected by the application.
- Not verified: session security, OAuth provider configuration, adapter compatibility, plugin behavior, auth flows, penetration testing or production readiness.
