---
repository: reflex-dev/agent-skills
url: https://github.com/reflex-dev/agent-skills
category: ai-coding-software-engineering
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, Reflex documentation skill and top-level license inventory inspected
---

# reflex-dev/agent-skills

**GitHub:** [https://github.com/reflex-dev/agent-skills](https://github.com/reflex-dev/agent-skills)  
**Category:** AI coding and software engineering / framework-specific agent skills  
**Default branch:** `main`  
**Audit status:** Manual static review of the skills catalogue, package metadata and one representative skill contract. No agent host, MCP server or Reflex app was run.

## Technology stack

- **Project type:** Agent Skills-standard documentation and workflow pack for the Reflex Python web framework.
- **Package:** `reflex-agent-skills`, version 0.1.0 in the inspected npm-style `package.json`.
- **Tooling:** Bun tests and Oxfmt formatting.
- **Agent hosts:** README documents Claude Code, Cursor, OpenCode, OpenAI Codex and Pi, with `npx skills` and manual-copy installation paths.
- **MCP:** README links a Reflex MCP server hosted at `https://build.reflex.dev`.
- **License:** `package.json` declares MIT; a root LICENSE file was not present in the inspected top-level listing.

## Core features

- Includes three named skills: `reflex-docs`, `setup-python-env` and `reflex-process-management`.
- Provides framework documentation covering components, state, events, styling, database, routing, authentication, deployment and custom React wrappers.
- Provides a workflow for setting up a Python virtual environment and installing Reflex.
- Provides instructions for compiling, running, reloading and debugging a Reflex application.
- The documentation skill explicitly warns that the agent's training knowledge may be outdated and instructs it to prefer current Reflex documentation.

## Why and how it is useful

This skill pack is useful when a coding agent is working on a Reflex application and needs framework-specific, current documentation rather than generic Python/React guidance. It reduces the amount of framework context that a developer must paste into each session, while keeping the actual coding work in the agent host.

## Evidence and verification status

- [Upstream README](https://github.com/reflex-dev/agent-skills/blob/main/README.md)
- [Package manifest](https://github.com/reflex-dev/agent-skills/blob/main/package.json)
- [Reflex documentation skill](https://github.com/reflex-dev/agent-skills/blob/main/skills/reflex-docs/SKILL.md)
- Verified: package version/license declaration, three skill names, documented supported hosts, MCP link and representative framework reference coverage.
- **License caveat:** The package manifest declares MIT, but the root LICENSE file was not present in the inspected listing. Check distribution/package contents and upstream terms before redistributing the repository itself.
- **Freshness caveat:** The skill links directly to the live Reflex documentation and asks the agent to prefer that source; it does not bundle a full versioned copy of all framework documentation.
- Not verified: skill loading on each listed host, MCP availability, documentation completeness or generated Reflex application correctness.
