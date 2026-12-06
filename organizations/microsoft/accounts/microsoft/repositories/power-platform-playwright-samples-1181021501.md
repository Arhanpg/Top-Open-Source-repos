# microsoft/power-platform-playwright-samples

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/power-platform-playwright-samples](https://github.com/microsoft/power-platform-playwright-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/power-platform-playwright-samples/blob/main/README.md)
- README blob SHA: 1f8278c746037492475737603ef8a8e2af867906
- README bytes captured: 23189
- README truncated at capture limit: False
- Repository ID: 1181021501
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference Playwright automation samples for Microsoft Power Platform, showcasing recommended patterns for testing model‑driven apps, canvas apps, custom pages, and Gen UX pages.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:29:41+00:00

### Short excerpt (up to 300 words)

> CANVAS_APP_ID=00000000-0000-0000-0000-000000000000 CANVAS_APP_TENANT_ID=00000000-0000-0000-0000-000000000000 npm install Your Test Project (clone npm install Microsoft takes the security

### README headings

- Table of Contents
- Getting Started
- Clone
- Install dependencies
- Build all packages
- Run the sample tests
- Step 1 — Install the Northwind Traders sample solution
- Step 2 — Set up environment variables
- -----------------------------------------------------------------------
- Power Apps / Maker Portal
- -----------------------------------------------------------------------
- Base URL of the Maker Portal (leave as-is unless using a preview URL)
- Your environment GUID — find it in the Maker Portal URL:
- make.powerapps.com/environments/<GUID>/...
- -----------------------------------------------------------------------
- Model-Driven App
- -----------------------------------------------------------------------
- Full URL of your MDA including the ?appid= parameter.
- How to find: open your app in the browser and copy the URL.
- -----------------------------------------------------------------------
- Canvas App
- -----------------------------------------------------------------------
- Option A — component IDs (toolkit builds the play URL automatically):
- App ID:    Maker Portal → select app → Details → App ID
- Tenant ID: Azure Portal → Azure Active Directory → Overview → Tenant ID
- Option B — full play URL (takes precedence over IDs above if set):
- CANVAS_APP_URL=https://apps.powerapps.com/play/e/<env-id>/a/<app-id>?tenantId=<tenant-id>
- -----------------------------------------------------------------------
- Microsoft Authentication
- -----------------------------------------------------------------------

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Tenant ID: Azure Portal → Azure Active Directory → Overview → Tenant ID

> CANVAS_APP_ID=00000000-0000-0000-0000-000000000000 CANVAS_APP_TENANT_ID=00000000-0000-0000-0000-000000000000

### Getting started and usage: Install dependencies

> npm install

### Architecture and design: Architecture

> Your Test Project (clone

### Technology and requirements: Install dependencies

> npm install

### Limitations and security: Security

> Microsoft takes the security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 483,106 |
| JavaScript | 825 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: prettier
- packages/e2e-tests/package.json (capture: captured) — dependency clues: @playwright/test, @types/node, dotenv, power-platform-playwright-toolkit, prettier, tsx, typescript
- packages/power-platform-playwright-toolkit/package.json (capture: captured) — dependency clues: @axe-core/playwright, @playwright/test, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, dotenv, eslint, playwright-core, playwright-ms-auth, prettier, ts-node, tsc-alias, tsx, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 45
- Forks at capture: 22
- Last updated: 2026-11-10T21:13:09Z
- Last pushed: 2026-10-28T17:53:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/power-platform-playwright-samples)
- [README](https://github.com/microsoft/power-platform-playwright-samples/blob/main/README.md)
- [Issues](https://github.com/microsoft/power-platform-playwright-samples/issues)
- [Releases](https://github.com/microsoft/power-platform-playwright-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
