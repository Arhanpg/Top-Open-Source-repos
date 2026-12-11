# microsoft/fsi-banking-payments-dispute-resolution-accelerator

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/fsi-banking-payments-dispute-resolution-accelerator](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator/blob/main/README.md)
- README blob SHA: e6591097022f7610f989f25cdaff9ec29aaed943
- README bytes captured: 26918
- README truncated at capture limit: False
- Repository ID: 1337627915
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:16:00+00:00

### Short excerpt (up to 300 words)

> The Payments Dispute Resolution pip install -r src/api/requirements.txt Verify your setup: azd

### README headings

- Payments Dispute Resolution Accelerator
- Solution Overview
- Business Scenario
- Dashboard
- Case Queue
- Case Detail
- Customer Portal (Dispute Submission Simulation)
- Quick Deploy
- Azure deployment prerequisites
- Deploy with `azd up`
- 1. Authenticate
- 2. Create an AZD environment (e.g. "dev")
- 3. Provision infrastructure + deploy both services in one command
- Tear down
- Deployed resource group
- GitHub Actions CI/CD
- Configuring OIDC authentication
- Local Development
- Local prerequisites
- Run the React app locally
- Local development modes
- Mode 1 — UI mock-only (no backend required)
- → http://localhost:5173
- Mode 2 — API with synthetic store (no Cosmos required)
- Terminal 1 — start the Functions host
- Health check: http://localhost:7071/api/health
- Cases:        http://localhost:7071/api/cases
- Mode 3 — Full local stack (UI + API synthetic, no cloud)
- Terminal 1 — Functions host (synthetic store)
- Terminal 2 — Vite dev server (proxies /api → localhost:7071)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> The Payments Dispute Resolution

### Getting started and usage: Install dependencies

> pip install -r src/api/requirements.txt

### Technology and requirements: Azure deployment prerequisites

> Verify your setup: azd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 715,685 |
| TypeScript | 536,708 |
| Bicep | 67,081 |
| JavaScript | 15,522 |
| CSS | 1,449 |
| HTML | 810 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- .squad/templates/package.json (capture: captured)
- src/api/requirements.txt (capture: captured) — dependency clues: azure-ai-documentintelligence, azure-ai-projects, azure-cosmos, azure-functions, azure-functions-durable, azure-identity, azure-search-documents, azure-storage-blob, openai
- src/customer-portal/package.json (capture: captured) — dependency clues: @fluentui/react-components, @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, react-router-dom, scheduler, typescript, vite
- src/web/package.json (capture: captured) — dependency clues: @fluentui/react-components, @playwright/test, @types/react, @types/react-dom, @vitejs/plugin-react, esbuild, react, react-dom, react-router-dom, recharts, scheduler, typescript, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-10-26T17:06:15Z
- Last pushed: 2026-12-05T03:04:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator)
- [README](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator/blob/main/README.md)
- [Issues](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator/issues)
- [Releases](https://github.com/microsoft/fsi-banking-payments-dispute-resolution-accelerator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
