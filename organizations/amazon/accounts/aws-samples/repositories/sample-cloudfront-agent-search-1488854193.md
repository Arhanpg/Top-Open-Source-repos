# aws-samples/sample-cloudfront-agent-search

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudfront-agent-search](https://github.com/aws-samples/sample-cloudfront-agent-search)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudfront-agent-search/blob/main/README.md)
- README blob SHA: ada376e04bcc986d0d07fd74df419d3575e8485b
- README bytes captured: 22899
- README truncated at capture limit: False
- Repository ID: 1488854193
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T08:20:24+00:00

### Short excerpt (up to 300 words)

> The flowchart below is The search function's endpoint

### README headings

- Agent search for a site behind Amazon CloudFront
- Search results for "how many trips is the dry-boil guard rated for"
- /journal/how-the-dry-boil-guard-works (score: 0.838)
- Why the guard is not set lower
- How it works
- Request sequence: a page is viewed and indexed
- Request sequence: an agent searches
- What keeps cached answers current
- What keeps the index current
- Deploy
- Try it
- 1. View a page. The response advertises the search route, and the page is indexed a few seconds later.
- 2. Or view every page in the sitemap once.
- 3. Ask.
- 4. Ask again: the answer comes from the CloudFront cache, until a page it quotes changes.
- What a real site needs, and how the sample handles it
- Use it in your own CDK app
- Letting the indexer through AWS WAF
- Query strings
- Content a page renders in the browser
- Security
- Limits and trade-offs
- Cost
- Tests
- Clean up
- Reporting security issues
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> The flowchart below is

### Limitations and security: Security

> The search function's endpoint

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 112,597 |
| Astro | 63,107 |
| TypeScript | 35,030 |
| CSS | 28,911 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, tsx, typescript
- service/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudfront, @aws-sdk/client-cloudfront-keyvaluestore, @aws-sdk/client-dynamodb, @aws-sdk/client-s3vectors, @aws-sdk/lib-dynamodb, @aws-sdk/signature-v4a, cheerio, fastify, turndown, turndown-plugin-gfm
- site/package.json (capture: captured) — dependency clues: @astrojs/node, @fontsource-variable/bricolage-grotesque, @fontsource-variable/instrument-sans, astro, sharp
- site/stubs/sharp/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-08T20:50:18Z
- Last pushed: 2026-12-08T19:41:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudfront-agent-search)
- [README](https://github.com/aws-samples/sample-cloudfront-agent-search/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudfront-agent-search/issues)
- [Releases](https://github.com/aws-samples/sample-cloudfront-agent-search/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
