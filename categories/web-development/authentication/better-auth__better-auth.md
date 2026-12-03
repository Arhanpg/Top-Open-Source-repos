---
repository: better-auth/better-auth
url: https://github.com/better-auth/better-auth
category: web-development
subcategory: authentication
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, packages/better-auth/package.json and MIT LICENSE.md inspected
---

# better-auth/better-auth

**GitHub:** [https://github.com/better-auth/better-auth](https://github.com/better-auth/better-auth)  
**Category:** Web development / TypeScript authentication and authorization framework  
**Default branch:** main  
**Audit status:** Manual static review of the TypeScript monorepo, core package manifest, plugin model and license. No application login flow, OAuth provider or MFA operation was configured or tested.

## Technology stack

- **Language/runtime:** TypeScript/JavaScript using ESM modules.
- **Core package:** better-auth 1.7.29 in the inspected package manifest.
- **Architecture:** Framework-agnostic authentication/authorization library with a plugin ecosystem and separate client/server exports.
- **Build/test:** TypeScript build, tsdown bundling, Vitest, type checks and package validation.
- **Integration model:** Database adapters, social/OAuth providers, client plugins and framework-specific handlers are composed by the application.
- **License:** MIT.

## Core features

- Provides authentication and authorization primitives for TypeScript applications.
- Offers email/password and social sign-in flows, sessions, account management and provider integrations.
- Uses plugins to add advanced capabilities such as two-factor authentication, multi-tenancy and other specialized identity workflows.
- Provides server/client APIs and framework adapters without forcing the application to use one web framework.
- Includes typed APIs, tests and examples for integrating authentication into an existing application.

## Why and how it is useful

Better Auth is useful for JavaScript/TypeScript teams that want to own their authentication layer rather than outsource every identity workflow to a hosted service. Its framework-agnostic design and plugin architecture make it a fit for Next.js, Hono and other TypeScript backends, while keeping sessions, users and identity data integrated with the application's storage layer.

## Evidence and verification status

- [Upstream README](https://github.com/better-auth/better-auth/blob/main/README.md)
- [Core package manifest](https://github.com/better-auth/better-auth/blob/main/packages/better-auth/package.json)
- [LICENSE.md](https://github.com/better-auth/better-auth/blob/main/LICENSE.md)
- Verified: package version, ESM exports, client/server package surface, build/test scripts, framework-agnostic positioning and MIT license.
- **Security caveat:** Authentication code sits on a critical trust boundary. Review cookie/session settings, CSRF/origin policy, OAuth callback validation, MFA recovery, rate limiting, secret management and database permissions before production use.
- **Compatibility caveat:** The monorepo and plugin packages evolve together. Pin the core and plugin versions and follow the migration guide when upgrading.
- Not verified: authentication correctness, cryptographic/session security, OAuth provider behavior, MFA recovery, adapter compatibility or production deployment.
