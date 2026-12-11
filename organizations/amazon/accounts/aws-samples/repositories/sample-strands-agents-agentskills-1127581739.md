# aws-samples/sample-strands-agents-agentskills

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-strands-agents-agentskills](https://github.com/aws-samples/sample-strands-agents-agentskills)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-strands-agents-agentskills/blob/main/README.md)
- README blob SHA: 24a4e15423646c4643607f4aab26100df980e68c
- README bytes captured: 14721
- README truncated at capture limit: False
- Repository ID: 1127581739
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agent Skills implementation for Strands Agents SDK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:31:47+00:00

### Short excerpt (up to 300 words)

> Agent Skills for Strands pip install -e . Python 3.13 or higher **Path validation**: Prevents directory

### README headings

- 🎥 Demo
- 📊 Skill Outputs
- 🎯 Project Introduction
- What are Agent Skills?
- Why are Agent Skills needed?
- Core Philosophy
- 1. Standard Compliance
- 2. Progressive Disclosure Implementation
- 3. Security
- 4. Skills as Meta-Tools
- 🔑 Core: 3 Implementation Patterns
- Pattern Comparison
- Data Flow of 3 Patterns
- Architecture
- Module Structure
- Quick Start
- System Requirements
- Installation
- Using requirements.txt
- Package installation (development mode)
- Code Samples
- Pattern 1: File-based (Filesystem-Based)
- 1. Skill discovery (Phase 1: load only metadata)
- 2. Generate system prompt (include only skill metadata)
- 3. Create Agent
- 4. Progressive Disclosure in action:
- Phase 1: metadata in system prompt
- Phase 2: LLM reads SKILL.md via file_read
- Phase 3: LLM reads resources via file_read
- Pattern 2: Tool-based

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Agent Skills for Strands

### Getting started and usage: Package installation (development mode)

> pip install -e .

### Technology and requirements: System Requirements

> Python 3.13 or higher

### Limitations and security: 3. Security

> **Path validation**: Prevents directory

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 294,905 |
| JavaScript | 54,039 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: colorama, plotly, strands-agents, strands-agents-tools, streamlit, strictyaml
- setup.py (capture: captured)
- skills/pptx/scripts/package.json (capture: captured) — dependency clues: playwright, pptxgenjs, sharp
- skills/pptx/scripts/node_modules/core-util-is/package.json (capture: captured) — dependency clues: tap
- skills/pptx/scripts/node_modules/detect-libc/package.json (capture: captured) — dependency clues: ava, benchmark, conventional-changelog-cli, eslint-config-standard, nyc, proxyquire, semistandard
- skills/pptx/scripts/node_modules/https/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 91
- Forks at capture: 10
- Last updated: 2026-12-04T18:43:16Z
- Last pushed: 2026-09-10T07:06:57Z
- Topics: agent-skills, agentic-ai, agents-as-tools, agentskills, multi-agent, skills, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-strands-agents-agentskills)
- [README](https://github.com/aws-samples/sample-strands-agents-agentskills/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-strands-agents-agentskills/issues)
- [Releases](https://github.com/aws-samples/sample-strands-agents-agentskills/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
