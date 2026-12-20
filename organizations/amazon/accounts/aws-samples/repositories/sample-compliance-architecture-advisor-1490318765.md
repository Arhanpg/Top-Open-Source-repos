# aws-samples/sample-compliance-architecture-advisor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-compliance-architecture-advisor](https://github.com/aws-samples/sample-compliance-architecture-advisor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-compliance-architecture-advisor/blob/main/README.md)
- README blob SHA: cef5d237d81ca476cb86cab1d268f68cbc601715
- README bytes captured: 24615
- README truncated at capture limit: False
- Repository ID: 1490318765
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T20:40:16+00:00

### Short excerpt (up to 300 words)

> **F**ramework-**O**ptimized **R**eference **G**eneration **E**ngine graph TB subgraph Browser["Browser, The public candidate deploys

### README headings

- Executive Summary
- Problem Statement
- Solution Architecture
- Implementation Guide
- 1. Create the Python environment used by the CDK app.
- 2. Confirm the account and Region before creating resources.
- 3. Bootstrap CDK. Do not ignore a bootstrap failure.
- 4. Deploy the five application stacks and both web applications.
- `sandbox` is the default configuration name.
- 5. Register the included fictional policy fixtures for a live evaluation.
- ROI Framework
- Security & Compliance Considerations
- API exposure and sign-in hardening
- Data protection controls
- Security validation
- Clean up
- Demo
- PACE - compliance evaluation
- ArchitectIQ - architecture advisory

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Executive Summary

> **F**ramework-**O**ptimized **R**eference **G**eneration **E**ngine

### Architecture and design: Solution Architecture

> graph TB subgraph Browser["Browser,

### Limitations and security: Security & Compliance Considerations

> The public candidate deploys

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,189,892 |
| Python | 454,841 |
| Shell | 23,442 |
| CSS | 10,976 |
| JavaScript | 7,390 |
| HTML | 5,932 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, constructs
- infra/requirements.txt (capture: captured) — dependency clues: PyYAML, aws-cdk-lib, constructs
- backend/pace/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-bedrock-agent, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @types/aws-lambda, @types/node, esbuild, typescript, zod
- frontend/architect-ui/package.json (capture: captured) — dependency clues: @react-pdf/renderer, @types/react, @types/react-dom, @vitejs/plugin-react, dompurify, jsdom, mermaid, react, react-dom, react-markdown, react-router-dom, remark-gfm, typescript, vite, vitest
- frontend/pace-ui/package.json (capture: captured) — dependency clues: @eslint/js, @radix-ui/react-accordion, @radix-ui/react-checkbox, @radix-ui/react-label, @radix-ui/react-slot, @react-pdf/renderer, @tailwindcss/postcss, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, class-variance-authority, clsx, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, lucide-react, postcss
- frontend/shared/package.json (capture: captured) — dependency clues: typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-18T14:47:54Z
- Last pushed: 2026-12-18T21:26:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-compliance-architecture-advisor)
- [README](https://github.com/aws-samples/sample-compliance-architecture-advisor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-compliance-architecture-advisor/issues)
- [Releases](https://github.com/aws-samples/sample-compliance-architecture-advisor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
