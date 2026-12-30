# google/codeql-action

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/codeql-action
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:45:47+00:00

## Project purpose

This action runs GitHub's industry-leading semantic code analysis engine, CodeQL, against a repository's source code to find security vulnerabilities. It then automatically uploads the results to GitHub so they can be displayed on pull requests and in the repository's security tab. CodeQL runs an extensible set of queries, which have been developed by the community and the GitHub Security Lab to find common vulnerabilities in your code.

## Why this project is used

Actions for running CodeQL analysis

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, CodeQL, JavaScript, Shell, Swift, PowerShell, Just, Java, C, C#, Ruby, Go, Kotlin, Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/artifact, @actions/artifact-legacy, @actions/cache, @actions/core, @actions/exec, @actions/github, @actions/glob, @actions/http-client, @actions/io, @actions/tool-cache, @ava/typescript, @eslint/compat, @eslint/eslintrc, @eslint/js, @microsoft/eslint-formatter-sarif, @octokit/plugin-retry, @octokit/request-error, @octokit/types, @schemastore/package, @types/archiver, @types/follow-redirects, @types/js-yaml, @types/node, @types/node-forge, @types/semver, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, archiver, ava, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-filenames, eslint-plugin-github, eslint-plugin-import, eslint-plugin-jsdoc, eslint-plugin-no-async-foreach, fast-deep-equal, follow-redirects, get-folder-size, glob, js-yaml, jsonschema, long, nock, node-forge, octokit, semver, sinon, typescript, uuid
- Build/package tools: Gradle build file, Cargo manifest, Bundler manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/actions/check-codescanning-config/index.ts, .github/actions/check-sarif/index.js, .github/actions/update-bundle/index.ts, src/actions-util.test.ts

## Setup and usage

- Usage: We recommend using default setup to configure CodeQL analysis for your repository. For more information, see "Configuring default setup for code scanning."
- Usage: You can also configure advanced setup for a repository to find security vulnerabilities in your code using a highly customizable code scanning configuration. For more information, see "Configuring advanced setup for code scanning" and "Customizing your advanced setup for code scanning."

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/codeql-action/blob/main/README.md
- README SHA: 94c6a6b290fb908bb0cf4168fd1ca9b2b90e7b36
- Manifests: package.json, tests/java-repo/build.gradle, tests/multi-language-repo/Cargo.toml, tests/multi-language-repo/Gemfile
- Sampled source files: .github/actions/check-codescanning-config/index.ts, .github/actions/check-sarif/index.js, .github/actions/update-bundle/index.ts, src/actions-util.test.ts
- Git tree state: captured
- Evidence fingerprint: d7abc3a5a6bb6c17ce32f720169c8d55f1d36b3ea8b4f512b7712c4331a1f56b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
