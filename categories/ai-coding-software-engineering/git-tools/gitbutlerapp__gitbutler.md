---
repository: gitbutlerapp/gitbutler
url: https://github.com/gitbutlerapp/gitbutler
category: ai-coding-software-engineering
subcategory: git-tools
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, Cargo.toml and FSL-1.1-MIT LICENSE.md inspected
---

# gitbutlerapp/gitbutler

**GitHub:** [https://github.com/gitbutlerapp/gitbutler](https://github.com/gitbutlerapp/gitbutler)  
**Category:** AI coding and software engineering / Git and branch workflow tools  
**Default branch:** `master`  
**Audit status:** Manual static review of the desktop/CLI architecture, Rust workspace, JavaScript build tooling and Fair Source license. No desktop build, repository mutation or forge account connection was performed.

## Technology stack

- **Core implementation:** Rust workspace with many crates for Git graph operations, repository context, databases, rebase, metadata and application functionality.
- **Desktop shell:** Tauri 2 is declared in the JavaScript workspace tooling; the project also provides the `but` command-line interface.
- **Frontend / build:** Node.js 24+, pnpm 12.5.1, TypeScript, Svelte/UI packages and Turborepo.
- **Testing:** Rust tests, TypeScript/UI tests, Playwright component/e2e tests and black-box integration tests are declared in the root package scripts.
- **License:** Functional Source License 1.1, MIT Future License (`FSL-1.1-MIT`).

## Core features

- Desktop GUI and CLI for managing existing Git repositories.
- Supports stacked branches and parallel/virtual branches so multiple lines of work can be organized without constant branch switching.
- Offers commit mutation operations such as amend, reword, move, split and squash.
- Maintains an undo/operations timeline for reviewing and reversing actions.
- Presents conflicts as first-class states and documents out-of-order conflict resolution.
- Integrates with GitHub, GitLab and Bitbucket for pull requests, branch lists and CI status.
- Includes AI helpers for commit messages, branch names and pull-request descriptions, plus agent hooks/skills for Git management.

## Why and how it is useful

GitButler is useful when developers or coding agents need to work on several changes in parallel while preserving a clear Git history. Its virtual/stacked branch model and operation timeline provide a more guided workflow than manually switching branches and running interactive rebase commands.

## Evidence and verification status

- [Upstream README](https://github.com/gitbutlerapp/gitbutler/blob/master/README.md)
- [JavaScript workspace manifest](https://github.com/gitbutlerapp/gitbutler/blob/master/package.json)
- [Rust workspace manifest](https://github.com/gitbutlerapp/gitbutler/blob/master/Cargo.toml)
- [FSL-1.1-MIT LICENSE](https://github.com/gitbutlerapp/gitbutler/blob/master/LICENSE.md)
- Verified: feature descriptions, Node/pnpm tooling, Rust workspace, Tauri build scripts and license text.
- **Critical license caveat:** FSL-1.1-MIT restricts “Competing Use” while the license is in effect. The license grants MIT use two years after each software version is made available. Do not describe the current source as immediately MIT without checking the relevant version's release date and license.
- **Git safety caveat:** GitButler can rewrite/move commits and manage branches. Review the selected repository state and recoverability before running destructive Git operations on important work.
- Not verified: build success, Git history correctness under all merge/rebase scenarios, forge authentication, conflict handling, AI suggestions or production security.
