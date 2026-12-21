# aws-samples/sample-quick-control

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-quick-control](https://github.com/aws-samples/sample-quick-control)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-quick-control/blob/main/README.md)
- README blob SHA: ca6f1a85a832230059d2fa4d9129c34da5c64bab
- README bytes captured: 28603
- README truncated at capture limit: False
- Repository ID: 1331933796
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Drive Amazon Quick on macOS programmatically - desktop app and web, one protocol (Chrome DevTools Protocol). Send messages, read replies, build dashboards and apps, run deep research, manage spaces. Python + uv; login markers and start URL are configurable.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T00:40:21+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-quick-control.git cd An orchestrator (Claude Code, **Never touches credentials**: this

### README headings

- 🎛️ sample-quick-control
- 🏗️ Architecture: two targets, one protocol (CDP)
- ✨ What it can do
- ✅ Prerequisites
- Environment variables (all optional, all defaulted)
- Typical setup: point at your own account and region
- Or override the start URL wholesale (trailing slash optional — the code normalizes it)
- If your sign-in redirect domain isn't covered by the defaults, add your own keyword
- 🚀 Quick start
- ── Desktop: make sure it runs with the debug port → ask a question → screenshot ──
- ── Web: one command brings up the persistent-profile instance ──
- ── Drive the web channel (the session persists; restarting the instance needs no re-login) ──
- 🧱 Content pipeline: HTML portal → Space → App
- 📦 Optional: install as a Claude Code Skill
- 1. Clone wherever you keep code (any path works)
- 2. Symlink it into the skills directory
- ⚠️ The directory name must match the `name` in SKILL.md's frontmatter (currently amazon-quick-control)
- 3. Verify
- 📂 The scripts
- 🧪 Tests
- CI (GitHub Actions, `.github/workflows/ci.yml`)
- ⚠️ Gotchas (learned the hard way)
- 🧹 Cleanup
- 1. Kill the debug Chrome instance (only the one on this dedicated profile — your main browser is untouched)
- 2. Delete the persistent profile directory (it holds the login cookie — you'll sign in again next time)
- 3. Dumps produced by the harvesting scripts
- 4. If you installed it as a Claude Code Skill, remove the symlink (this does not delete your clone)
- 5. Delete the clone itself
- 🔐 Security
- 🤝 Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 🚀 Quick start

> git clone https://github.com/aws-samples/sample-quick-control.git cd

### Architecture and design: 🏗️ Architecture: two targets, one protocol (CDP)

> An orchestrator (Claude Code,

### Limitations and security: 🔐 Security

> **Never touches credentials**: this

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 303,178 |
| Makefile | 1,687 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: playwright, pytest, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 36
- Forks at capture: 1
- Last updated: 2026-12-07T16:20:09Z
- Last pushed: 2026-12-17T06:38:12Z
- Topics: amazon-quick, automation, browser-automation, cdp, chrome-devtools-protocol, macos, python, sample-code, uv

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-quick-control)
- [README](https://github.com/aws-samples/sample-quick-control/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-quick-control/issues)
- [Releases](https://github.com/aws-samples/sample-quick-control/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
