# aws-samples/sample-CryptaMap

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-CryptaMap](https://github.com/aws-samples/sample-CryptaMap)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-CryptaMap/blob/main/README.md)
- README blob SHA: 00c1eaef0f7681e0d42439ccc54bcc842cedb286
- README bytes captured: 36919
- README truncated at capture limit: False
- Repository ID: 1276936874
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Discover cryptographic assets across 99 AWS service scanners and emit a CycloneDX 1.7 CBOM, a prioritized post-quantum (PQC) migration roadmap, MITRE PQCC workbook, and Security Hub ASFF findings — org-wide, read-only, local-first.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:46:25+00:00

### Short excerpt (up to 300 words)

> CryptaMap runs in two single account (CLI) org

### README headings

- CryptaMap
- Dashboard
- Try it in two minutes (synthetic data, no AWS account)
- Architecture at a glance
- Quick start
- Command reference (verified forms)
- Path 1 — Demo (synthetic data, no AWS)
- Path 2 — Single-account live scan
- If your ~/.aws/config is clean, --profile works directly:
- Then view YOUR scan (note: --dir, not a positional path):
- Path 3 — Deployed org fan-out (whole organization)
- Deploy the org fan-out — ALL stacks, because orgScanningEnabled=true changes
- the Security/Scanner stacks too (orchestrator role, role swap, StackSet).
- orgScanningEnabled MUST be set or you get a single-account scheduled scan,
- NOT org-wide coverage (see warning below).
- No-deploy middle option: `org-merge-files`
- each account: cryptamap --regions … -o ./out-<account>   (produces a *.cbom.json)
- then merge them all into one org CBOM + roadmap, offline (note: --in, comma-separated globs):
- Safety, residency, and retention (read before deploying org-wide)
- Data residency
- Retention (results auto-expire)
- What gets scanned (99 scanners)
- What CryptaMap does NOT scan (the absolute list)
- ⛔ Cannot scan honestly (10) — no API returns the posture, so any verdict would be fabricated
- 🕓 Deferred to a later version (59) — buildable and honest, but low PQC leverage and/or low India-FSI adoption
- 🔁 Out of scope (30) — delegates to a covered service, or has no crypto surface of its own
- Risk scoring — Mosca's Theorem
- Compliance frameworks
- Configuration
- Output formats

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> CryptaMap runs in two

### Architecture and design: Architecture at a glance

> single account (CLI) org

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 2,986,014 |
| TypeScript | 360,726 |
| Shell | 31,784 |
| JavaScript | 12,352 |
| Makefile | 6,730 |
| HTML | 2,936 |
| CSS | 329 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/acm, github.com/aws/aws-sdk-go-v2/service/acmpca, github.com/aws/aws-sdk-go-v2/service/apigateway, github.com/aws/aws-sdk-go-v2/service/apigatewayv2, github.com/aws/aws-sdk-go-v2/service/appmesh, github.com/aws/aws-sdk-go-v2/service/appstream, github.com/aws/aws-sdk-go-v2/service/appsync, github.com/aws/aws-sdk-go-v2/service/athena, github.com/aws/aws-sdk-go-v2/service/backup, github.com/aws/aws-sdk-go-v2/service/bedrock, github.com/aws/aws-sdk-go-v2/service/bedrockagent
- Makefile (capture: captured)
- cdk/go.mod (capture: captured)
- cdk/package.json (capture: captured) — dependency clues: @types/node, @types/source-map-support, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- dashboard/go.mod (capture: captured)
- dashboard/package.json (capture: captured) — dependency clues: @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, html2pdf.js, react, react-dom, react-router-dom, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-09-28T13:06:36Z
- Last pushed: 2026-09-11T01:18:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-CryptaMap)
- [README](https://github.com/aws-samples/sample-CryptaMap/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-CryptaMap/issues)
- [Releases](https://github.com/aws-samples/sample-CryptaMap/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
