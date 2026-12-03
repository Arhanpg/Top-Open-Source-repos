---
repository: multica-ai/andrej-karpathy-skills
url: https://github.com/multica-ai/andrej-karpathy-skills
category: ai-coding-software-engineering
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, CLAUDE.md and Cursor rule inspected; root listing checked for license and package manifests
---

# multica-ai/andrej-karpathy-skills

**GitHub:** [https://github.com/multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)  
**Category:** AI coding and software engineering / coding-agent instruction files  
**Default branch:** `main`  
**Audit status:** Manual static review of the instruction content and supported installation paths. No Claude Code/Cursor plugin was installed or tested.

## Technology stack

- **Project type:** Portable coding-agent behavior guidelines, not an executable agent, model or conventional software package.
- **Primary artifacts:** Root `CLAUDE.md` and `.cursor/rules/karpathy-guidelines.mdc`.
- **Host integrations:** Claude Code plugin/marketplace instructions and Cursor project rules; the README also describes copying the guidance into a project's instruction file.
- **Runtime dependencies:** No application runtime or root package manifest was present in the inspected top-level listing.
- **License:** No root LICENSE file was present in the inspected top-level listing; reuse permissions are therefore not established by the files reviewed.

## Core features

- Packages four behavior principles for coding assistants:
  1. Think before coding and state assumptions.
  2. Prefer the simplest implementation that satisfies the request.
  3. Make surgical changes and avoid unrelated refactoring.
  4. Define verifiable success criteria and use tests/verification loops.
- Provides the same general guidance in a Cursor rule marked `alwaysApply: true`.
- Supports installing the instructions as a Claude Code plugin or copying them into a project-level `CLAUDE.md`.
- README includes English and Chinese guidance and links to examples/customization notes.

## Why and how it is useful

This repository is useful as a compact instruction layer for reducing common coding-agent failure modes such as silent assumptions, overengineering, unrelated edits and claims of completion without verification. It is a prompt/rule pack: results depend on whether the target host loads the instructions and follows them.

## Evidence and verification status

- [Upstream README](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/README.md)
- [CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md)
- [Cursor rule](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/.cursor/rules/karpathy-guidelines.mdc)
- Verified: four principles, instruction content, Claude/Cursor installation paths and absence of a root license/package manifest in the inspected listing.
- **Attribution caveat:** The repository describes the guidelines as inspired by observations attributed in its README to Andrej Karpathy. The repository is not itself a model or an official software project from that individual.
- **License caveat:** No root LICENSE file was found in the checked listing. Do not infer that the instructions are MIT/open-source simply because they are publicly visible; obtain permission or confirm the upstream license before redistributing them.
- Not verified: plugin marketplace installation, host auto-loading behavior, behavioral improvement, or permission to redistribute.
