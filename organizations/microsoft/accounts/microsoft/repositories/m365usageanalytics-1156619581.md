# microsoft/M365UsageAnalytics

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/M365UsageAnalytics](https://github.com/microsoft/M365UsageAnalytics)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/M365UsageAnalytics/blob/main/README.md)
- README blob SHA: f9f3b4b5210412338bd6107c0ba42bd79c0061ec
- README bytes captured: 52306
- README truncated at capture limit: False
- Repository ID: 1156619581
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Power BI template that analyzes M365 app usage across Teams, Outlook, Word, Excel, and PowerPoint from your Unified Audit Log. Segment users by activity tiers, track engagement trends, and identify Copilot licensing priorities.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:05:11+00:00

### Short excerpt (up to 300 words)

> This section walks you The following are known

### README headings

- 🧠 M365 Copilot Readiness Report
- User-level Microsoft 365 adoption and Copilot readiness, powered by Purview audit logs.
- 🧪 Try the synthetic demo first
- 🚀 Quick Start
- Before you begin
- Step 1. Export your data
- Path A — PAX script (recommended, one command does everything)
- Path B — Manual 4-pull Purview export (recommended for medium / large tenants)
- Path D — Entra user export
- 1. Auto-discover every Copilot-related SKU in your tenant.
- The -match 'Copilot' pattern catches: Microsoft_365_Copilot, Microsoft_365_Copilot_Trial,
- Microsoft_365_Copilot_for_GCC, Microsoft_365_Copilot_for_Education_Faculty,
- Microsoft_Copilot_Studio, CCIBOTS_PRIVPREV_VIRAL, Copilot_for_Sales, etc.
- 2. Print the matched SKUs so you can audit before exporting.
- 3. (Optional) Scope down — uncomment to exclude industry Copilots from `hasLicense`.
- Leave commented to count every Copilot product as licensed.
- $copilotSkus = $copilotSkus | Where-Object { $_.SkuPartNumber -notmatch 'Sales|Finance|Service' }
- 4. Export every user with a hasLicense flag = TRUE if they hold any matched SKU.
- Validating your Copilot license count
- Step 2. Process the Purview exports
- Step 3. Open in Power BI Desktop
- 🔄 Refreshing Data Over Time
- 📊 What This Dashboard Shows
- 🖥️ Report Preview
- ⚖️ How Weighting Works
- Score Calculation
- Profile Presets
- Action Category Thresholds
- 🔑 Roles & Permissions
- Purview Audit Log — Manual Export

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 🚀 Quick Start

> This section walks you

### Limitations and security: ⚠️ Known Issues & Workarounds

> The following are known

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 125,749 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 13
- Forks at capture: 5
- Last updated: 2026-11-24T06:32:12Z
- Last pushed: 2026-10-30T19:27:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/M365UsageAnalytics)
- [README](https://github.com/microsoft/M365UsageAnalytics/blob/main/README.md)
- [Issues](https://github.com/microsoft/M365UsageAnalytics/issues)
- [Releases](https://github.com/microsoft/M365UsageAnalytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
