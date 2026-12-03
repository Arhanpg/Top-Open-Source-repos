---
repository: usebruno/bruno-cli-action
url: https://github.com/usebruno/bruno-cli-action
category: developer-productivity-utilities
subcategory: api-testing-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, action.yml, package.json and MIT LICENSE inspected
---

# usebruno/bruno-cli-action

**GitHub:** [https://github.com/usebruno/bruno-cli-action](https://github.com/usebruno/bruno-cli-action)  
**Category:** Developer productivity and utilities / API testing automation for GitHub Actions  
**Default branch:** `main`  
**Audit status:** Manual static review of the composite GitHub Action definition, Node setup, Bruno CLI installation and license. No GitHub workflow or Bruno collection was executed.

## Technology stack

- **Integration:** GitHub Actions composite action.
- **Runtime:** Sets up Node.js 22.
- **CLI:** Installs and runs `@usebruno/cli`; the `bru-version` input defaults to `latest`.
- **Action implementation:** Bash scripts plus a Node.js JUnit result parser using fast-xml-parser.
- **License:** MIT.

## Core features

- Runs Bruno CLI commands from a GitHub Actions workflow.
- Accepts a command, Bruno CLI version and collection working directory as inputs.
- Supports collection runs and other `bru` subcommands.
- Parses JUnit reports and exposes exit code, passed, failed, total and duration outputs to later workflow steps.
- Propagates a non-zero Bruno exit code to fail the workflow.
- Allows test results to be published using separate GitHub Actions such as test reporters and artifact upload actions.

## Why and how it is useful

Bruno CLI Action is useful when teams keep API collections in a repository and want to run them automatically in CI/CD. It is a small integration layer around Bruno CLI rather than a standalone API testing tool; the collections and assertions are managed separately in Bruno.

## Evidence and verification status

- [Upstream README](https://github.com/usebruno/bruno-cli-action/blob/main/README.md)
- [Action definition](https://github.com/usebruno/bruno-cli-action/blob/main/action.yml)
- [package.json](https://github.com/usebruno/bruno-cli-action/blob/main/package.json)
- [MIT LICENSE](https://github.com/usebruno/bruno-cli-action/blob/main/LICENSE)
- Verified: Node 22 setup, required/optional inputs, output contract, JUnit parser integration and MIT license.
- **Supply-chain caveat:** The CLI version defaults to `latest`; pin `bru-version` for repeatable CI runs. Pin third-party GitHub Actions to reviewed immutable commit SHAs according to the organization's workflow policy.
- **Secrets caveat:** API collection environments may contain credentials. Use GitHub Secrets or other secret stores and avoid committing production tokens in collection files.
- Not verified: action execution, Bruno CLI compatibility, JUnit output correctness, workflow permissions or CI reliability.
