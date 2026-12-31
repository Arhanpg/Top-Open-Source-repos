# awslabs/create-aws-sdk-repro

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/create-aws-sdk-repro
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:03:05+00:00

## Project purpose

[apache-badge]: https://img.shields.io/badge/license-APACHE2-blue.svg [apache-url]: https://github.com/awslabs/create-aws-sdk-repro/blob/main/LICENSE

## Why this project is used

A tool that generates ready-to-run project environments for AWS SDK for JavaScript v3

## Core features

- **Service autocomplete**: Search across @aws-sdk/client-* packages with fuzzy matching (flexible search that finds close matches): **Service autocomplete**: Search across @aws-sdk/client-* packages with fuzzy matching (flexible search that finds close matches)
  - Evidence: README.md#Features
- **Typo detection**: Uses Levenshtein distance, a measure of character differences (max 2 edits), to suggest corrections for mistyped services and regions: **Typo detection**: Uses Levenshtein distance, a measure of character differences (max 2 edits), to suggest corrections for mistyped services and regions
  - Evidence: README.md#Features
- **Dynamic operation discovery**: Temporarily installs the selected SDK package to discover available operations and extract the correct client name (such as Dyn: **Dynamic operation discovery**: Temporarily installs the selected SDK package to discover available operations and extract the correct client name (such as DynamoDBClient not DynamodbClient)
  - Evidence: README.md#Features
- **Region validation**: AWS regions with display names, format validation, and underscore-to-hyphen correction: **Region validation**: AWS regions with display names, format validation, and underscore-to-hyphen correction
  - Evidence: README.md#Features
- **Kebab-case input**: Operations entered in kebab-case format (lowercase with hyphens, such as list-buckets) are automatically converted to ListBucketsCommand: **Kebab-case input**: Operations entered in kebab-case format (lowercase with hyphens, such as list-buckets) are automatically converted to ListBucketsCommand
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @changesets/cli, prompts, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/sdks/javascript/environments/browser/templates/index.js, src/sdks/javascript/environments/react-native/templates/App.js, src/cli.js, src/operations.js

## Setup and usage

- Usage: npm create @aws-sdk/repro
- Usage: After running npm start in the generated project, you should see the API response printed to the console. If you see a credentials error, verify your AWS credentials are configured correctly by running aws sts get-caller-identity.
- Usage: > **Note:** Running the generated projects makes API calls to AWS services, which may incur charges based on standard AWS pricing. Review pricing for the services you use and clean up resources when finished.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/create-aws-sdk-repro/blob/main/README.md
- README SHA: 0da85a0ced221ff5eb603664ad05bd952e4cbb88
- Manifests: package.json
- Sampled source files: src/sdks/javascript/environments/browser/templates/index.js, src/sdks/javascript/environments/react-native/templates/App.js, src/cli.js, src/operations.js
- Git tree state: captured
- Evidence fingerprint: 5af7e5c683f1233a90bd81c96387d33418804667ad50b62f811afe68f82efaa9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
