# microsoft/BootcampLabTestPlugin

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BootcampLabTestPlugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:23:22+00:00

## Project purpose

A Claude Code plugin that **audits and builds** labs in a target lab repository end-to-end, driving the live product UI with Playwright.

## Why this project is used

Test the Agents Bootcamp Labs in automated fashion and raise PRs for the issues.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/Build-OverviewPdf.py

## Setup and usage

- Installation: The plugin works in both **Claude Code** and **GitHub Copilot CLI** (same skill-discovery model). Both runtimes resolve the plugin from the same marketplace — microsoft/BootcampLabTestPlugin — so there are no per-machine path edits to clone into. Pick whichever runtime(s) you want.
- Installation: > **✅ Preferred install method (both runtimes): add the marketplace, then install the plugin.** This is the recommended path — it handles placement and updates for you. Manual git clone is only a fallback (see docs/installation.md).
- Installation: **Claude Code** (primary, fully tested) — run these two slash commands:
- Installation: /plugin marketplace add microsoft/BootcampLabTestPlugin
- Installation: /plugin install mcs-lab-auditor@BootcampLabTestPlugin
- Installation: **GitHub Copilot CLI** — add the marketplace, **then** install (the order matters: install resolves @BootcampLabTestPlugin only after the marketplace is registered). Use either the non-interactive copilot subcommands **or** the interactive slash commands:
- Installation: copilot plugin marketplace add microsoft/BootcampLabTestPlugin
- Installation: copilot plugin install mcs-lab-auditor@BootcampLabTestPlugin

## Limitations and caveats

- Limitations: - **Windows-only**, due to DPAPI.
- Limitations: - **No per-machine path edits.** The mcs-labs repo path is resolved (and auto-cloned if missing) by scripts/Resolve-LabRepo.ps1 for **both** audit and build modes; all plugin-internal paths use $env:CLAUDE_PLUGIN_ROOT. Override the repo location with $env:MCS_LABS_REPO or the mcs_labs_repo_path_candidates list in config/judge-config.yml (details).
- Limitations: - **mcs-labs new-lab toolchain drift**: the root lab-config.yml + Generate-Labs.ps1 documented in that repo's NEW_LAB_CHECKLIST.md are absent upstream, so build mode registers new labs by writing _labs/ .md + the _data/lab-config.yml entry directly (it auto-detects and uses the generator if it returns).
- Limitations: - **Per-instance workshop-portal flow** (Skillable-style). The default mcs-labs instance uses config/workshop.yml; a custom instance sets its own portal in its lab-instances.yml entry. Adapting the redemption flow itself (e.g. a non-Skillable portal) still requires editing references/workshop-redemption.md (how-to).
- Limitations: - **Screenshots aren't attached to issues** — gh issue create doesn't support inline file uploads; screenshots stay in local run artifacts and are referenced by path in the issue body.
- Limitations: - **No automatic tenant cleanup**. Orphan agents created during testing accumulate; the user manages tenant hygiene separately. (Deliberate — see ADR-004.)

## Evidence and provenance

- README: https://github.com/microsoft/BootcampLabTestPlugin/blob/main/README.md
- README SHA: 99dc39cecc4d3ff780a2ade9d6f5b763520445d6
- Manifests: none
- Sampled source files: scripts/Build-OverviewPdf.py
- Git tree state: captured
- Evidence fingerprint: 5adfde5d490246beebaef4ee44945080035515d3f1cc9b3aa69ff641c9696a48

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
