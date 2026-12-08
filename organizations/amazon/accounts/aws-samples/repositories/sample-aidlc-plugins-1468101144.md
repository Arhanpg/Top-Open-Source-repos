# aws-samples/sample-aidlc-plugins

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aidlc-plugins](https://github.com/aws-samples/sample-aidlc-plugins)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aidlc-plugins/blob/main/README.md)
- README blob SHA: dded0fe466200c4cffd4b0c980e21c9fc09eb212
- README bytes captured: 22922
- README truncated at capture limit: False
- Repository ID: 1468101144
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how to extend AI-DLC (awslabs/aidlc-workflows) through its plugin mechanism without changing the engine: five plugins that add prose to existing stages, add new stages and a new scope, and ship knowledge files and small converter tools, each packaged per AI coding tool and installed by the AI from an INSTALL.md.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:23:04+00:00

### Short excerpt (up to 300 words)

> AI-DLC has no command AI-DLC 2.11.5 installed (aidlc See CONTRIBUTING for more

### README headings

- sample-aidlc-plugins
- Prerequisites
- Use
- For plugin authors — authoring form and apply procedure
- Which tools — `<tools-dir>`
- Distribute — a zip per tool, one prompt to install
- Apply — once per plugin (development)
- 1. 🔴 PRE-FLIGHT — verify in /tmp copies of one tree per harness, made by `aidlc config` of
- the target release (<trees-root>/r<release digits>/{kiro-ide,claude,kiro-v2,codex,opencode})
- (drops, graph compile, idempotence), then sync into the copy (step 3) and read where each
- block landed: `grep -n '<!-- plugin:<plugin>:' <stage file>` and the step title above it.
- 🔴🔴 "resolved" is not "bound correctly" — **read those step titles.** A stage that drops
- a step renumbers everything after it: one anchor then vanishes (and would be
- dropped) while another survives and binds to the wrong step. The silent one is
- worse. ⇒ **an anchor means a title, not a number.** (A vanished anchor is a
- `[degraded]` drop: direct compose still exits 0, sync rejects the result.)
- On exit 1 the fix belongs in the authoring form (`<plugin>/contributions/`),
- not in the tree.
- 2. Validate and build the projection for the harness
- 3. Install the projection the host's way and sync — the steps in install/<tool>.md
- (Claude Code / Codex: local marketplace + install, then sync; Kiro: drop the
- projection's .kiro folder into the project, then)
- 🔴 `aidlc engine plugin sync --help` RAN a sync on 2.11.3 (no help flag); 2.11.4 prints
- the usage. Run sync only inside the scratch tree.
- 4. Prerequisites the seam cannot carry — tell the AI:
- "Read <plugin>/prerequisites/INSTALL.md to the end and follow it."
- (visual-mockups, ua-plugin, graphify-plugin; project-overview and requirements-handoff have none)
- 5. 🔴 Judge by the artifact — exit code is not a judgement: plugin-test's JSON and the landed
- blocks in the copies (step 1), and in $TARGET the rows of the judgement table below
- Prerequisites ship in `prerequisites/`

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Distribute — a zip per tool, one prompt to install

> AI-DLC has no command

### Technology and requirements: Prerequisites

> AI-DLC 2.11.5 installed (aidlc

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 106,020 |
| Python | 44,222 |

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
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-24T23:21:17Z
- Last pushed: 2026-11-23T02:49:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aidlc-plugins)
- [README](https://github.com/aws-samples/sample-aidlc-plugins/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aidlc-plugins/issues)
- [Releases](https://github.com/aws-samples/sample-aidlc-plugins/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
