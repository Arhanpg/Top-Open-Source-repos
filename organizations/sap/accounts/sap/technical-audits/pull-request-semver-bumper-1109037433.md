# SAP/pull-request-semver-bumper

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/pull-request-semver-bumper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:43:55+00:00

## Project purpose

This repository provides a suite of **Composite GitHub Actions** that automate semantic version bumping directly within your Pull Requests. By handling versioning before the merge, it ensures your main branch is always clean, versioned, and ready for deployment.

## Why this project is used

An extensible suite of GitHub Actions for semantic version bumping using Conventional Commits. Powered by a flexible JavaScript core, it supports Python, Maven, NPM out-of-the-box and is easily adapted for any build system.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/exec, @types/jest, @types/js-yaml, @types/node, @types/semver, @vercel/ncc, actions-toolkit, husky, jest, js-yaml, mentions-regex, parse-commit-message, pom-parser, semver, simple-git, test, ts-jest, typescript
- Build/package tools: npm-compatible manifest, Maven project manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/actions/core/src/index.ts, .github/actions/core/__mocks__/@actions/core.ts, .github/actions/core/jest.config.js, .github/actions/core/src/git/git.test.ts

## Setup and usage

- GitHub Marketplace Usage: You can use this action directly from the GitHub Marketplace. It supports multiple project types via the type input.
- GitHub Marketplace Usage: uses: sap/pull-request-semver-bumper@v1
- GitHub Marketplace Usage: type: 'npm' # Options: npm, maven, python, version-file, helm
- GitHub Marketplace Usage: token: ${{ secrets.GITHUB_TOKEN }}

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/pull-request-semver-bumper/blob/main/README.md
- README SHA: 8692340b1462dda1aaa0c85290c663edb7def028
- Manifests: test-resources/maven/pom.xml, test-resources/npm/package.json, test-resources/python/pyproject.toml, .github/actions/core/package.json, .github/actions/core/dist/package.json
- Sampled source files: .github/actions/core/src/index.ts, .github/actions/core/__mocks__/@actions/core.ts, .github/actions/core/jest.config.js, .github/actions/core/src/git/git.test.ts
- Git tree state: captured
- Evidence fingerprint: 5bb49ebc627cb5fe7b9cffe3e26268515a8d6fa67c344eb6f8cd676b8e2ea25c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
