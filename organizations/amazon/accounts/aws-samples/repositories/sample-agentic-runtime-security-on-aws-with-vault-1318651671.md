# aws-samples/sample-agentic-runtime-security-on-aws-with-vault

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-runtime-security-on-aws-with-vault](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault/blob/main/README.md)
- README blob SHA: 1b04cb7a1623838739fca53f87ee0d7fdc0c1f8b
- README bytes captured: 22232
- README truncated at capture limit: False
- Repository ID: 1318651671
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:31:11+00:00

### Short excerpt (up to 300 words)

> Step-by-step **hands-on** AWS Workshop

### README headings

- Agentic Runtime Security on AWS
- Delivery
- Quick start (admin)
- 1. Preview the workshop content locally before deploying anything
- 2. Verify your CLI tools + AWS account + Bedrock access
- 3. Deploy the full stack and run all use-case verifications
- 4. Spot-check each use case (run individually as needed)
- 5. Tear down everything (no orphans)
- Required licenses (must obtain before deploy)
- Browser-trusted TLS (shared magic-DNS domain)
- Optional: pre-built images from GHCR (bring your own)
- Workshop content (preview + publish)
- Preview locally — auto-downloads the AWS Workshop Studio preview CLI on first run,
- caches it at workshop/tmp/preview_build, then serves http://localhost:8080.
- Open that URL in a browser to read the workshop exactly as attendees will.
- Sync diagram SVGs from assets/ into workshop/static/images/ (run before publish).
- Publish to AWS Workshop Studio with an explicit version tag.
- Slide deck (presenter mode)
- Live present (opens browser at http://localhost:1948, hot-reloads on edit)
- Export to PDF for offline / printed handouts.
- --print-size 1280x720 is REQUIRED: it matches the PDF page to the 16:9 slide
- size. Without it reveal-md prints a ~4:3 page and clips the right edge.
- One-page flyer
- Regenerate assets/flyer/workshop-flyer.html — open or print it from a browser.
- ...and a print-ready PDF alongside it, for sending to a printer or attaching.
- ...and an Outlook-safe rich-HTML version, for pasting into an email.
- Admin-only test + diagnostic scripts
- What gets deployed
- Use cases (admin TL;DR)
- Repo map

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Agentic Runtime Security on AWS

> Step-by-step **hands-on** AWS Workshop

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 921,263 |
| HCL | 515,859 |
| Python | 365,755 |
| TypeScript | 284,587 |
| HTML | 215,763 |
| Svelte | 202,776 |
| JavaScript | 19,026 |
| CSS | 11,402 |
| Smarty | 5,450 |
| Dockerfile | 1,990 |
| Lua | 497 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- workshop/package.json (capture: captured) — dependency clues: cspell, lint-staged, markdown-link-check, markdownlint-cli2, prettier, prettier-plugin-sh
- applications/uc3-agent/Dockerfile (capture: captured)
- applications/uc3-agent/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, hvac, psycopg2-binary, pydantic, pyjwt, python-json-logger, strands-agents, strands-agents-tools, uvicorn
- applications/banking-app/agent/Dockerfile (capture: captured)
- applications/banking-app/agent/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, httpx, hvac, pydantic, strands-agents, strands-agents-tools, uvicorn
- applications/banking-app/mcp-server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-31T20:17:48Z
- Last pushed: 2026-11-03T01:40:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault)
- [README](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-runtime-security-on-aws-with-vault/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
