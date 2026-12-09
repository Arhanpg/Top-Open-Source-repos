# aws-samples/sample-multi-account-bedrock-quota-increase

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-account-bedrock-quota-increase](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase/blob/main/README.md)
- README blob SHA: 169f2f51a7f7f627d7bf24bebb22907477a7a490
- README bytes captured: 22576
- README truncated at capture limit: False
- Repository ID: 1317519710
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:55:15+00:00

### Short excerpt (up to 300 words)

> **Node.js 18+** (npx ships **Run state** is a

### README headings

- bedrock-quota-increase
- Choosing which accounts to target
- Prerequisites
- Required IAM permissions
- Enabling model access
- How the quota request works
- Commands
- `request`
- Acting on a run later
- See the cases (offline — last-known state from the local YAML state file)
- See the cases with their live case state (pending / resolved). Adding
- --start-url logs in, queries Service Quotas + Support for each request's
- current state, and refreshes the local manifest to match — so a case AWS
- closed shows as resolved even if you never ran `close` yourself.
- Note: AWS does not expose the approve/deny *decision* for a Bedrock quota
- case through either API, so `list` reports only whether the backing case is
- still open (pending) or closed (resolved), not whether it was granted. A
- pending case may be in review or waiting on a reply from you — open the
- support case in the AWS console for the decision or any pending questions.
- Add a note to every case in the run (inline, or from a file with --body-file)
- Close every case in the run
- Adding new models
- How to test
- 1. Local checkout — build and preview (no AWS calls)
- Preview the run: arg parsing, model catalog, subject/marker generation.
- --dry-run never touches AWS, so it needs no credentials or support plan.
- Interactive model picker (omit --llm):
- 2. Test the `npx` path exactly as your customer will
- 3. End-to-end against a real account (creates a real case)
- Submit one request, then immediately close its backing case.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> **Node.js 18+** (npx ships

### Limitations and security: Notes & limitations

> **Run state** is a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 148,619 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-organizations, @aws-sdk/client-service-quotas, @aws-sdk/client-sso, @aws-sdk/client-sso-oidc, @aws-sdk/client-support, @types/node, typescript, yaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-12-04T23:50:58Z
- Last pushed: 2026-10-15T16:04:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase)
- [README](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase/issues)
- [Releases](https://github.com/aws-samples/sample-multi-account-bedrock-quota-increase/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
