---
repository: aider-ai/aider
url: https://github.com/Aider-AI/aider
category: ai-coding-software-engineering
subcategory: coding-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, requirements references and LICENSE.txt inspected
---

# aider-ai/aider

**GitHub:** [https://github.com/Aider-AI/aider](https://github.com/Aider-AI/aider)  
**Category:** AI coding and software engineering / terminal pair-programming agent  
**Default branch:** `main`  
**Audit status:** Manual static review of the pair-programming workflow, Python package metadata and Apache license. No Aider installation, model call or repository-editing session was executed.

## Technology stack

- **Language/runtime:** Python 3.10 to below 3.15 in the inspected package metadata.
- **Package:** PyPI project `aider-chat`, CLI entry point `aider`.
- **Packaging:** Setuptools with dynamic dependencies read from requirements files and version metadata generated through setuptools-scm.
- **LLM connections:** Supports hosted and local model providers through documented model configuration; optional dependency groups include browser and Playwright helpers.
- **Developer workflow:** Terminal UI, Git integration, repository map, image/web-page context, voice input and automatic lint/test integration are described in the README.
- **License:** Apache-2.0.

## Core features

- Terminal-based AI pair programming for new and existing codebases.
- Builds a repository map to help the model understand larger projects.
- Supports many programming languages and multiple hosted/local LLM providers.
- Can edit code and automatically commit changes with Git, making diffs and undo operations accessible through familiar Git workflows.
- Supports IDE/editor use, image and web-page context, voice-to-code and automatic linting/testing after edits.
- Includes benchmark, documentation and automated test directories in the source tree.

## Why and how it is useful

Aider is useful when developers want an LLM pair programmer that works directly in a local Git repository rather than only answering questions in a web chat. Its repository map, Git-aware edits and test/lint feedback loop make it suited to iterative changes across existing projects.

## Evidence and verification status

- [Upstream README](https://github.com/Aider-AI/aider/blob/main/README.md)
- [Package metadata](https://github.com/Aider-AI/aider/blob/main/pyproject.toml)
- [LICENSE.txt](https://github.com/Aider-AI/aider/blob/main/LICENSE.txt)
- Verified: package name/CLI, Python range, setuptools metadata, documented model/editor/Git/testing capabilities and Apache-2.0 license.
- **Compatibility caveat:** Aider's Python range and requirements vary across releases. Use the selected PyPI version's constraints, especially when mixing optional browser/Playwright dependencies or local-model packages.
- **Model caveat:** Aider is a client/orchestration tool; model access, pricing, rate limits and data handling depend on the provider or local runtime selected.
- Not verified: installation, model-specific coding quality, Git safety, benchmark rankings, edit correctness or runtime performance.
