# aws-samples/sample-claude-code-agent-team

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-claude-code-agent-team](https://github.com/aws-samples/sample-claude-code-agent-team)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-claude-code-agent-team/blob/main/README.md)
- README blob SHA: 9fae1ab594ac00e576f3a9f42452aac80902ed89
- README bytes captured: 37116
- README truncated at capture limit: False
- Repository ID: 1199100886
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Team of specialized AI agents that collaborate through a spec-driven development process. Full Stack Developer parent orchestrates dynamically sized pools of specialists: Coding, DevOps, Review, and Solutions Architect agents. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:39:12+00:00

### Short excerpt (up to 300 words)

> This repo provides a **Hook path resolution.** The 1. Install Claude Code main agent as fullstack-agent Claude Code installed Node.js See SECURITY.md for the

### README headings

- Claude Code Multi-Agent Development Sample
- Overview
- How It Works
- Prerequisites
- Quick Start
- The bundled settings.json wires hooks via $CLAUDE_PROJECT_DIR. When installing
- globally, rewrite the hook commands to $HOME/.claude/hooks/ — see
- "Hook path resolution" below.
- Back up your current config
- Copy agents, rules, skills, hooks (-n won't overwrite existing files)
- Then manually merge into your existing files:
- - settings.json: merge the "env", "enabledPlugins", and "hooks" keys (rewrite
- hook paths from $CLAUDE_PROJECT_DIR to $HOME/.claude/hooks/ — see below)
- No .mcp.json ships — plugins provide the MCP capability
- Common Usage Prompts
- Repository Structure
- Key Concepts
- Rules
- Skills
- Hooks
- Task shape
- Verification sentinel
- Bypass tokens
- Verifying hooks are wired
- Should exit 2 (block) with "Missing: [role] tag..." on stderr
- Should exit 0 (allow)
- Should exit 0 (fail-open)
- Optional Commands
- Plugins
- Speed & Orchestration Modes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repo provides a

### Features and capabilities: No .mcp.json ships — plugins provide the MCP capability

> **Hook path resolution.** The

### Getting started and usage: Quick Start

> 1. Install Claude Code

### Architecture and design: How It Works

> main agent as fullstack-agent

### Technology and requirements: Prerequisites

> Claude Code installed Node.js

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 13,862 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 75
- Forks at capture: 15
- Last updated: 2026-12-03T21:48:52Z
- Last pushed: 2026-10-05T21:08:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-claude-code-agent-team)
- [README](https://github.com/aws-samples/sample-claude-code-agent-team/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-claude-code-agent-team/issues)
- [Releases](https://github.com/aws-samples/sample-claude-code-agent-team/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
