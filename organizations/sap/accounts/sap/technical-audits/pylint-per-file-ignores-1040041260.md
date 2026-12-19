# SAP/pylint-per-file-ignores

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/pylint-per-file-ignores
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:21:41+00:00

## Project purpose

This pylint plugin will enable per-file-ignores in your project!

## Why this project is used

A pylint plugin to ignore error codes per file.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pylint
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: pylint_per_file_ignores/__init__.py, pylint_per_file_ignores/_plugin.py

## Setup and usage

- Usage: Add a list of patterns and codes you would like to ignore following : , .
- Usage: The patterns are matched using globs.
- Usage: Newlines between codes are supported.
- Usage: > Prior to v2.0.0, pylint-per-file-ignores did not use globs but regex.
- Usage: > When migrating, please check your configuration carefully.
- Usage: Please note, that if two patterns applies the same files, the last configuration will be used.
- Usage: /folder_1/*:missing-function-docstring,W0621,W0240,C0115
- Usage: [pylint.MESSAGES CONTROL]

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/pylint-per-file-ignores/blob/main/README.md
- README SHA: 85572e3bb6239219a540d9f21643874dbe7b78cf
- Manifests: pyproject.toml, test/test_config_parsing/test_config_pyproject_toml/pyproject.toml, test/test_config_parsing/test_without_per_file_ignores/pyproject.toml, test/test_plugin/test_multi_job/pyproject.toml, test/test_plugin/test_no_config/pyproject.toml, test/test_plugin/test_with_pyproject_toml/pyproject.toml
- Sampled source files: pylint_per_file_ignores/__init__.py, pylint_per_file_ignores/_plugin.py
- Git tree state: captured
- Evidence fingerprint: 87e66d9ec0934ac4942253fee3fb4c1b7b6997866ff262d1d63c698d5be9c1c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
