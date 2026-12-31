# google/country-tracker

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/country-tracker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:08:56+00:00

## Project purpose

**This project is intended for demonstration purposes only. It is not intended for use in a production environment.**

## Why this project is used

A collaborative travel tracker and interactive world map built with Next.js, TypeScript, and Mantine UI, featuring pluggable PocketBase and Firebase backends.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HCL, JavaScript, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @mantine/core, @mantine/hooks, @tanstack/react-virtual, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-simple-maps, babel-jest, eslint, eslint-config-next, firebase, jest, jest-environment-jsdom, next, pocketbase, postcss, postcss-preset-mantine, postcss-simple-vars, react, react-dom, react-simple-maps, swr, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __tests__/lib/countries.test.ts, __tests__/lib/services/firebase/authService.test.ts, __tests__/lib/services/firebase/friendsRepository.test.ts, __tests__/lib/services/firebase/groupRepository.test.ts

## Setup and usage

- 🚀 Quick Start: Ensure you are using the correct Node version specified in our .nvmrc file:
- 🚀 Quick Start: cp config/countries.example.json config/countries.json
- 🚀 Quick Start: echo 'NEXT_PUBLIC_POCKETBASE_URL="http://127.0.0.1:8090"' >> .env.local
- 🚀 Quick Start: Open http://localhost:3000 inside your web browser. By default, the application runs on PocketBase with native email/password authentication and zero external cloud dependencies. If you prefer to use Firebase instead, set NEXT_PUBLIC_BACKEND_TYPE="firebase" in .env.local and see the Firebase Guide.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/country-tracker/blob/main/README.md
- README SHA: 562ba57e3526b651e6d8c869fba78c635fb61a09
- Manifests: Dockerfile, package.json
- Sampled source files: __tests__/lib/countries.test.ts, __tests__/lib/services/firebase/authService.test.ts, __tests__/lib/services/firebase/friendsRepository.test.ts, __tests__/lib/services/firebase/groupRepository.test.ts
- Git tree state: captured
- Evidence fingerprint: 94426b0402fe0a758a2bca44c4a39d82059118f6e9cbadbd807eae3ada5b98a5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
