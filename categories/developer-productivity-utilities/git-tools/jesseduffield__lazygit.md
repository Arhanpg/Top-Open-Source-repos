---
repository: jesseduffield/lazygit
url: https://github.com/jesseduffield/lazygit
category: developer-productivity-utilities
subcategory: git-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, go.mod, MIT LICENSE and terminal UI command model inspected
---

# jesseduffield/lazygit

**GitHub:** [https://github.com/jesseduffield/lazygit](https://github.com/jesseduffield/lazygit)  
**Category:** Developer productivity and utilities / terminal Git interface  
**Default branch:** `master`  
**Audit status:** Manual static review of the Git TUI, Go module, release/build tooling and license. No repository history was modified and no Git operation was executed.

## Technology stack

- **Language/runtime:** Go 1.26.7 in the inspected `go.mod`.
- **Terminal UI:** Go TUI built using terminal rendering, input and layout libraries.
- **Git integration:** Uses Git through local process/repository operations rather than replacing Git's underlying object model.
- **Build/distribution:** Go module, Makefile, GoReleaser and release binaries for common platforms.
- **License:** MIT.

## Core features

- Provides a terminal UI for common Git workflows.
- Supports staging/unstaging, commits, branches, tags, stash, remotes, cherry-pick, rebase, merge and interactive conflict workflows.
- Shows repository status and diffs in a navigable multi-panel interface.
- Supports custom keybindings and configurable workflows.
- Helps users discover and run Git commands without memorizing every CLI option.

## Why and how it is useful

Lazygit is useful for developers who prefer a visual, keyboard-driven Git workflow in the terminal. It can make staging, branch management and reviewing diffs easier while continuing to use normal Git repositories and commands.

## Evidence and verification status

- [Upstream README](https://github.com/jesseduffield/lazygit/blob/master/README.md)
- [Go module](https://github.com/jesseduffield/lazygit/blob/master/go.mod)
- [MIT LICENSE](https://github.com/jesseduffield/lazygit/blob/master/LICENSE)
- [Documentation](https://github.com/jesseduffield/lazygit/tree/master/docs)
- Verified: Go module/toolchain version, README feature scope, release/build configuration references and MIT license.
- **Git safety caveat:** Lazygit exposes operations that can rewrite history or discard changes. Understand the selected branch/working tree and create backups before destructive operations such as reset, rebase or force-push.
- **Version caveat:** The inspected `master` branch declares Go 1.26.7; published binaries may have been built from a different tagged release. Use the matching release documentation when packaging or building.
- Not verified: Git-operation correctness, platform-specific terminal behavior, keybinding conflicts, performance or compatibility with every Git hosting provider.
