---
repository: astral-sh/ruff
url: https://github.com/astral-sh/ruff
category: developer-productivity-utilities
subcategory: code-quality
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, MIT LICENSE and Python package/editor integration positioning inspected
---

# astral-sh/ruff

**GitHub:** [https://github.com/astral-sh/ruff](https://github.com/astral-sh/ruff)  
**Category:** Developer productivity and utilities / Python linting and formatting  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust workspace, Python tooling distribution, lint/format feature set and license. No source tree was linted or formatted.

## Technology stack

- **Core implementation:** Rust workspace; `Cargo.toml` declares Rust 2024 edition and Rust 1.98.
- **Distribution:** Python package and standalone executable distribution documented by the README.
- **Workspace version snapshot:** `ruff` and `ruff_linter` crate entries show version 0.17.6 in the inspected manifest.
- **Tooling:** `pyproject.toml` configuration, editor integrations, playground, CI and rule documentation.
- **License:** MIT, with third-party dependency notices included in the root LICENSE.

## Core features

- Combines Python linting and formatting in a single tool written in Rust.
- Provides more than 900 built-in lint rules, including native implementations of popular Flake8 plugin rules.
- Can replace or consolidate workflows built around Flake8, isort, Black, pydocstyle and pyupgrade, depending on the rules/configuration used.
- Supports automatic fixes, caching and hierarchical configuration for monorepos.
- Provides editor integrations and a language-server workflow.
- Includes Python 3.15 compatibility, according to the current README.

## Why and how it is useful

Ruff is useful for standardizing Python code quality and formatting with one fast tool. It can reduce the number of separate lint/format dependencies and provide quick feedback locally, in editors and in CI. Existing projects should migrate rule-by-rule and compare the selected Ruff rules with their current tooling rather than assuming identical behavior by default.

## Evidence and verification status

- [Upstream README](https://github.com/astral-sh/ruff/blob/main/README.md)
- [Rust workspace manifest](https://github.com/astral-sh/ruff/blob/main/Cargo.toml)
- [MIT LICENSE and third-party notices](https://github.com/astral-sh/ruff/blob/main/LICENSE)
- [Rule documentation](https://docs.astral.sh/ruff/rules/)
- Verified: workspace edition/Rust baseline, crate version snapshot, documented 900+ rules, formatting/fix/cache/editor features and MIT license.
- **Performance caveat:** The README advertises 10–100x speedups over existing tools. That is a project claim and varies with repository size, cache state, rules and hardware; no benchmark was reproduced.
- **Migration caveat:** Ruff aims for parity with established tools but not all plugins/options behave identically. Review the selected rules, exclusions and fixes before replacing an existing pipeline.
- Not verified: rule correctness, formatter equivalence, benchmark results, editor compatibility or CI outcomes.
