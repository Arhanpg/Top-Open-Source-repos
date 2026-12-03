---
repository: astral-sh/ty
url: https://github.com/astral-sh/ty
category: developer-productivity-utilities
subcategory: type-checking
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, MIT LICENSE and supported language-server/editor documentation inspected
---

# astral-sh/ty

**GitHub:** [https://github.com/astral-sh/ty](https://github.com/astral-sh/ty)  
**Category:** Developer productivity and utilities / Python type checker and language server  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust-based type checker, diagnostics, editor/LSP features and license. No Python project was type-checked and no editor session was run.

## Technology stack

- **Implementation:** Rust.
- **Target language:** Python.
- **Interfaces:** CLI checker, editor language server and browser playground.
- **Editor integrations:** README links to VS Code, PyCharm, Neovim and other editors.
- **License:** MIT.

## Core features

- Performs static type checking on Python projects.
- Provides contextual diagnostics, configurable rule levels, per-file overrides and suppression comments.
- Supports partially typed code and redeclarations to ease adoption in existing projects.
- Provides a language server with navigation, completion, code actions, auto-imports, inlay hints and hover documentation.
- Uses incremental analysis to update editor feedback as files change.
- Includes advanced typing features such as intersection types, type narrowing and reachability-based analysis.

## Why and how it is useful

ty is useful for Python teams that want static type checking and IDE feedback as part of everyday development. Its language-server design brings diagnostics and navigation directly into the editor, while project-level checks can be added to CI.

## Evidence and verification status

- [Upstream README](https://github.com/astral-sh/ty/blob/main/README.md)
- [MIT LICENSE](https://github.com/astral-sh/ty/blob/main/LICENSE)
- [Official documentation](https://docs.astral.sh/ty/)
- [Editor integration guide](https://docs.astral.sh/ty/editors/)
- Verified: Rust implementation, Python type-checking scope, language-server/editor capabilities, type-system feature descriptions and MIT license.
- **Performance caveat:** README advertises 10x–100x speed over mypy and Pyright. These are project claims and depend on repository size, cache state, configuration and hardware; no benchmark was reproduced here.
- **Maturity caveat:** ty is a newer type checker with an evolving type system and configuration surface. Validate its diagnostics against the project's expected typing semantics before replacing an established checker.
- Not verified: diagnostic soundness, type-system compatibility, editor performance, benchmark claims or CI behavior.
