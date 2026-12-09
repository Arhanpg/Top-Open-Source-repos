# aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency/blob/main/README.md)
- README blob SHA: 862d4efb76fa8f7b9714545d64f8b8956e180aab
- README bytes captured: 61990
- README truncated at capture limit: False
- Repository ID: 1348611339
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:32:48+00:00

### Short excerpt (up to 300 words)

> The **only deployable artifact Example Regions are shown; 1. **AWS Enterprise Support**

### README headings

- Amazon Connect Customer Chaos Engineering with FIS and ACGR Traffic Transition
- Contents
- Why chaos-test a contact centre
- What FIS contributes
- Architecture
- The four experiments
- How each experiment stays distinguishable
- Experiment 1 — the account-lookup Lambda fails
- Experiment 2 — DynamoDB is unreachable
- Experiment 3 — the Lex code hook becomes too slow to be useful
- Experiment 4 — a bad config value parks the caller on an unstaffed queue
- Why you must wait before calling (Experiments 1 and 3)
- Detection and traffic transition
- Why traffic transition is deliberately delayed
- Prerequisites
- Installation
- Step 1 — clone the repository and set your environment
- REPLACE both — the values below only show the expected shape.
- An ACGR replica shares the SAME instance id, so the two ARNs differ only by Region.
- Step 2 — deploy both Regions
- Creates the code bucket, zips and uploads the Lambdas, deploys the source Region,
- reads the Lex GR bot/alias ids from its outputs, then deploys the replica Region.
- Deploy ONE Region. Run it again for the replica Region, adding the replicated Lex ids.
- Step 3 — the things CloudFormation cannot do
- The steps CloudFormation cannot do: seed the tables, associate the phone number with
- ConnectChaos-Menu, wire the replicated Lex alias into the replica instance, and reset
- traffic to 100% source. Idempotent, safe to re-run.
- Step 4 — verify before spending any phone calls
- Checks both Regions. Must exit 0 before you place a single test call.
- Parameters

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> The **only deployable artifact

### Architecture and design: Architecture

> Example Regions are shown;

### Technology and requirements: Prerequisites

> 1. **AWS Enterprise Support**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 72,960 |
| Makefile | 34,430 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-09T18:17:04Z
- Last pushed: 2026-11-09T18:16:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency)
- [README](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency/issues)
- [Releases](https://github.com/aws-samples/sample-chaos-engineering-in-amazon-connect-customer-global-resiliency/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
