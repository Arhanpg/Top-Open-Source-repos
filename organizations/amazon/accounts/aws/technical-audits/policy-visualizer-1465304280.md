# aws/policy-visualizer

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/policy-visualizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:41:40+00:00

## Project purpose

> **Disclaimer:** This tool is sample code provided for educational purposes. It is not intended for production use without additional security review and testing. Its findings are a starting point and do not replace IAM Access Analyzer policy validation or your own review.

## Why this project is used

Visualize, check and compare AWS IAM policies in your browser. Everything runs locally.

## Core features

- Draws the policy, its statements, and their actions, resources, principals,: Draws the policy, its statements, and their actions, resources, principals,
  - Evidence: README.md#What it does
- Describes each statement in plain English and lists its permissions in a: Describes each statement in plain English and lists its permissions in a
  - Evidence: README.md#What it does
- Runs offline checks and reports findings. See Findings.: Runs offline checks and reports findings. See Findings.
  - Evidence: README.md#What it does
- Compares the policy with a previous version.: Compares the policy with a previous version.
  - Evidence: README.md#What it does
- Shows whether this one policy allows an action on a resource (Check access).: Shows whether this one policy allows an action on a resource (Check access).
  - Evidence: README.md#What it does
- Builds a narrower policy from the permissions you mark as needed (Optimize).: Builds a narrower policy from the permissions you mark as needed (Optimize).
  - Evidence: README.md#What it does
- Exports the diagram as PNG or PDF, and copies findings as Markdown.: Exports the diagram as PNG or PDF, and copies findings as Markdown.
  - Evidence: README.md#What it does
- Optionally replaces account IDs, resource names, and other identifying: Optionally replaces account IDs, resource names, and other identifying
  - Evidence: README.md#What it does

## Technology stack

- Languages: TypeScript, HTML, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @playwright/test, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, html-to-image, jsdom, jspdf, react, react-dom, typescript, vite, vitest, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/App.test.tsx, src/App.tsx, src/components/CheckAccessTab.tsx, src/components/CompareTab.tsx

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/policy-visualizer/blob/main/README.md
- README SHA: e90581fcd79d0becfed05f358336427bab5e1eb1
- Manifests: package.json
- Sampled source files: src/App.test.tsx, src/App.tsx, src/components/CheckAccessTab.tsx, src/components/CompareTab.tsx
- Git tree state: captured
- Evidence fingerprint: a4329fb1a06b035758a0f1dc303bd7f978f353979686cd82b23116659ae9b122

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
