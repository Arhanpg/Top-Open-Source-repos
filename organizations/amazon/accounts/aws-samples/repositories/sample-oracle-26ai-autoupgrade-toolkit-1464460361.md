# aws-samples/sample-oracle-26ai-autoupgrade-toolkit

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-oracle-26ai-autoupgrade-toolkit](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit/blob/main/README.md)
- README blob SHA: b224ad0643c0981cb7ed29ed6a0a4e990110ec54
- README bytes captured: 62629
- README truncated at capture limit: False
- Repository ID: 1464460361
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:51:01+00:00

### Short excerpt (up to 300 words)

> The toolkit **does not See **SECURITY.md** for the

### README headings

- Oracle 19c non‑CDB → 26ai PDB Migration Toolkit
- Table of contents
- 0. Glossary (plain English)
- 1. What this toolkit does, in one picture
- 2. The two ways you can run it (topologies)
- A. Two hosts with OS/SSH access to the source (the standard case)
- B. Source reached over Oracle Net (no SSH or OS login to the source)
- The tool always runs ON the target host (a hard prerequisite)
- 3. Prerequisites — what must exist before you start
- Prerequisite gotcha: glibc relink on a freshly unzipped home
- 4. Folder layout
- 5. Quick start
- 1. Make your config from the template and edit it.
- …edit conf/migration.conf for your site (section 6 explains every key)…
- 2. (Optional) only if you need a password (e.g. SSH password transport or an Oracle Net source):
- …put the password in it, then set SECRETS_FILE=/home/you/.migration/secrets.env in the config…
- 3. ALWAYS dry-run first. This validates, prints the plan, and renders every
- template, WITHOUT touching any database or host.
- 4. Run for real. With no step flags it resumes from the first step not yet done.
- 6. Configuration reference — every key explained
- 6.1 SOURCE_* — the 19c database you migrate from
- 6.2 TARGET_* — the host with the homes and the CDB
- 6.3 TRANSPORT_* — how the backup gets to the target
- 6.4 AUTOUPGRADE_* — the upgrade/plug‑in phase
- 6.5 BEHAVIOR_* and global toggles
- 6.6 Values the toolkit derives for you (don't set these)
- 7. Secrets file
- edit it, then in migration.conf set:
- SECRETS_FILE=/home/you/.migration/secrets.env
- 8. How files get from source to target (transport, in depth)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: 3. Prerequisites — what must exist before you start

> The toolkit **does not

### Limitations and security: 19. Security notes

> See **SECURITY.md** for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 140,221 |
| Go Template | 13,731 |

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
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-19T18:33:18Z
- Last pushed: 2026-11-20T15:35:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit)
- [README](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit/issues)
- [Releases](https://github.com/aws-samples/sample-oracle-26ai-autoupgrade-toolkit/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
