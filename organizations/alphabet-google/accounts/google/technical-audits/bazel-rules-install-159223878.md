# google/bazel_rules_install

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bazel_rules_install
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:17:03+00:00

## Project purpose

This is not an officially supported Google product.

## Why this project is used

Bazel rules for installing build results. Similar to `make install`.

## Core features

- [ ] installer rule:: [ ] installer rule:
  - Evidence: README.md#Features
- [x] Installs given file(s) in a directory.: [x] Installs given file(s) in a directory.
  - Evidence: README.md#Features
- [ ] Installs a directory tree.: [ ] Installs a directory tree.
  - Evidence: README.md#Features
- [x] Prevents accidental installation of debug builds.: [x] Prevents accidental installation of debug builds.
  - Evidence: README.md#Features
- [ ] Renames installed files.: [ ] Renames installed files.
  - Evidence: README.md#Features
- [ ] Selects a sensible default install prefix.: [ ] Selects a sensible default install prefix.
  - Evidence: README.md#Features
- [ ] When needed asks for write access (sudo).: [ ] When needed asks for write access (sudo).
  - Evidence: README.md#Features
- [ ] OS support:: [ ] OS support:
  - Evidence: README.md#Features

## Technology stack

- Languages: Starlark, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/run_buildifier.sh, scripts/run_examples.sh, scripts/run_regen_docs.sh, scripts/run_tests.sh

## Setup and usage

- Usage: Run the installer using bazel run. The following example installs foo in
- Usage: bazel run //src/path/to/pkg:install_foo -- ~/bin

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bazel_rules_install/blob/main/README.md
- README SHA: 6c8ff68037a4cbeaec55154bae0ba4b0cb51a97a
- Manifests: none
- Sampled source files: scripts/run_buildifier.sh, scripts/run_examples.sh, scripts/run_regen_docs.sh, scripts/run_tests.sh
- Git tree state: captured
- Evidence fingerprint: 350eb02be0a1fcfd14d81bd7b167e6aa89418843a3a6c9f7d35f4ae504e3936a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
