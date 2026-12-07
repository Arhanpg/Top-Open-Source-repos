# aws-samples/sample-agent-skill-eval

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-skill-eval](https://github.com/aws-samples/sample-agent-skill-eval)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-skill-eval/blob/main/README.md)
- README blob SHA: ce70750326c422575fcfefbaa2e7a2706385879e
- README bytes captured: 8491
- README truncated at capture limit: False
- Repository ID: 1182171065
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:47:58+00:00

### Short excerpt (up to 300 words)

> There are two ways skill-eval audit /path/to/skill --include-all

### README headings

- Agent Skill Eval — Is That Skill Any Good?
- Installation
- Option A: CLI Tool (for developers)
- Install from source
- Now use it
- Option B: Agent Skill (for AI agents)
- Cross-client standard (works with any agent that supports agentskills.io)
- For Claude Code specifically
- What It Measures
- Quick Start
- Is this skill safe?
- Score: 92/100 (Grade: A) — 0 criticals, 2 warnings
- Generate eval scaffolds for a new skill
- Created evals/evals.json (3 template cases)
- Created evals/eval_queries.json (6 template queries)
- Full evaluation with unified grade
- Unified Score: 88/100 (Grade: B)
- Audit: 92 (×0.40) | Functional: 85 (×0.40) | Trigger: 90 (×0.20)
- Check for regressions after changes
- No regressions detected (baseline: 92, current: 94)
- All Commands
- Scoring
- Scan Scope
- Default: scan skill content only
- Full: scan everything (useful for full repo security review)
- Self-Eval: Why This Matters
- Default scan — only skill content (SKILL.md, scripts/)
- Score: 96/100 (Grade: A) — 0 criticals, 0 warnings, 2 infos
- Full scan — includes test fixtures with intentional anti-patterns
- Score: 0/100 (Grade: F) — 60+ criticals from tests/fixtures/

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> There are two ways

### Limitations and security: Full: scan everything (useful for full repo security review)

> skill-eval audit /path/to/skill --include-all

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 531,619 |
| Shell | 4,392 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: pytest, pytest-cov, pyyaml
- tests/fixtures/mcp-skill/scripts/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 30
- Forks at capture: 3
- Last updated: 2026-11-24T03:40:44Z
- Last pushed: 2026-05-27T12:29:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-skill-eval)
- [README](https://github.com/aws-samples/sample-agent-skill-eval/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-skill-eval/issues)
- [Releases](https://github.com/aws-samples/sample-agent-skill-eval/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
