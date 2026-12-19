# google/atlassian-addons-audit-sheet

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/atlassian-addons-audit-sheet
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:06:16+00:00

## Project purpose

This tool will synchronize the list of Enabled User-Installed plugins in JIRA, Confluence, and Bitbucket with a Google Sheet for documentation and auditing.

## Why this project is used

This tool will synchronize the list of Enabled User-Installed plugins in JIRA, Confluence, and Bitbucket with a Google Sheet for documentation and auditing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: audit.py, config_audit.py

## Setup and usage

- Getting Started: You will need to update **config_audit.py** for your environment:
- Getting Started: * **google_sheet_url** - URL of your Google Sheet. A sample that you can copy is here:
- Getting Started: https://docs.google.com/spreadsheets/d/1iBHfz0TOyPxC3JRQp30v2Qs9lHbKfwOG-eZ53BK_ok0/edit#gid=0
- Getting Started: * Replace YOURGOOGLESHEET with your Google Sheet URL.
- Getting Started: * **target_url** - Sheet Names and URLs of your Confluence, JIRA, and Stash servers.
- Getting Started: * Replace YOURCONFLUENCESERVER with URL to your Confluence server.
- Getting Started: * Replace YOURJIRASERVER with URL to your Jira server.
- Getting Started: * Replace YOURBITBUCKETSERVER with URL to your Stash/Bitbucket server.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/atlassian-addons-audit-sheet/blob/master/README.md
- README SHA: 5a3b632a2e5c55d46decc86d9ec268c3b2f195b1
- Manifests: none
- Sampled source files: audit.py, config_audit.py
- Git tree state: captured
- Evidence fingerprint: ed47d4408c7da1a4d967d50f36d2b763dc7e2a6fdbf3f0042c8bb86ffd17dd2d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
