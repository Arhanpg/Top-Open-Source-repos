---
repository: junegunn/fzf
url: https://github.com/junegunn/fzf
category: developer-productivity-utilities
subcategory: search-and-navigation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod and MIT LICENSE inspected
---

# junegunn/fzf

**GitHub:** [https://github.com/junegunn/fzf](https://github.com/junegunn/fzf)  
**Category:** Developer productivity and utilities / command-line fuzzy finder  
**Default branch:** `master`  
**Audit status:** Manual static review of the fuzzy-search engine, interactive terminal toolkit, shell/editor integration and license. No large dataset benchmark or shell configuration was run.

## Technology stack

- **Language/runtime:** Go; `go.mod` declares Go 1.23.0.
- **Terminal UI:** Go terminal libraries for interactive selection, input handling and rendering.
- **Distribution:** Single-binary releases with installation scripts and package-manager support.
- **Integrations:** Shell key bindings/completions and editor integrations are documented in the repository.
- **License:** MIT.

## Core features

- General-purpose command-line fuzzy finder and interactive terminal toolkit.
- Filters arbitrary input streams and supports interactive selection from files, history, processes and other shell-generated lists.
- Provides programmable key bindings, actions, previews and event-driven workflows.
- Supports multi-select, custom layouts, sorting and command execution based on selected results.
- Can serve as a building block for custom shell scripts and terminal interfaces.

## Why and how it is useful

fzf is useful for quickly searching and selecting from large lists in a terminal. It is commonly integrated into shell workflows for file navigation, command history, Git branches and custom command menus, while remaining composable with standard Unix pipelines.

## Evidence and verification status

- [Upstream README](https://github.com/junegunn/fzf/blob/master/README.md)
- [Go module](https://github.com/junegunn/fzf/blob/master/go.mod)
- [MIT LICENSE](https://github.com/junegunn/fzf/blob/master/LICENSE)
- [Shell integration documentation](https://github.com/junegunn/fzf/tree/master/shell)
- Verified: Go toolchain declaration, fuzzy finder/terminal toolkit scope, shell/editor integration and MIT license.
- **Input-scope caveat:** fzf operates on input supplied by other commands. The safety and correctness of a workflow also depend on the command that generates the candidates and the action executed after selection.
- Not verified: search quality for a particular corpus, terminal compatibility, shell integration behavior, large-list performance or release packaging.
