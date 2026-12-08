# aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf/blob/main/README.md)
- README blob SHA: 60a1d99f48d7f46b19f7d0527ceee93381df28d3
- README bytes captured: 18659
- README truncated at capture limit: False
- Repository ID: 1180860242
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:09:11+00:00

### Short excerpt (up to 300 words)

> ... One CloudFront distribution does AWS account with AWS See CONTRIBUTING for more

### README headings

- Automated Format Conversion for AI Agents using Amazon CloudFront and AWS WAF
- Core Idea
- Architecture
- Request flow (synchronous)
- Generation pipeline (asynchronous)
- Why network calls
- Why API Gateway for the signal origin
- Cache strategy
- Prerequisites
- Deploy
- Try it
- Browser request (returns HTML)
- AI bot request with Accept: text/markdown (first time returns HTML with x-format-status: queued;
- the viewer-request function has beaconed format_needed)
- Wait about a minute (generation, then KVS propagation), then repeat: markdown with frontmatter,
- x-format-status: served
- Getting Started
- HTML → Markdown Comparison
- Key Design Decisions
- Do-Not-Convert Configuration
- Cost
- Clean Up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> ...

### Architecture and design: Architecture

> One CloudFront distribution does

### Technology and requirements: Prerequisites

> AWS account with AWS

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 62,854 |
| HTML | 41,231 |
| JavaScript | 7,612 |
| CSS | 3,619 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudfront-keyvaluestore, @aws-sdk/signature-v4a, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, turndown, turndown-plugin-gfm, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-06-02T16:08:04Z
- Last pushed: 2026-11-18T21:02:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf)
- [README](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf/issues)
- [Releases](https://github.com/aws-samples/sample-automated-markdowns-for-agents-using-cloudfront-and-waf/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
