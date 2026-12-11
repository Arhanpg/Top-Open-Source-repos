# aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation/blob/master/README.md)
- README blob SHA: a44520d81eb8bfb3f3051af557c0bbecbad08fdc
- README bytes captured: 6575
- README truncated at capture limit: False
- Repository ID: 267904747
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This application "listens" for a ticket creation event from Zendesk, analyses the ticket for negative sentiment, tags the ticket accordingly and invokes an automated workflow (Step function) that escalates the ticket's priority according to your SLA wait times.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:22:59+00:00

### Short excerpt (up to 300 words)

> 1. Create an AWS This application deploys 4 AWS CLI already configured

### README headings

- Automated ticket analysis and escalation
- Intro
- Requirements
- Installation Instructions
- Parameter Details
- Escalation Wait time parameters
- Zendesk Integration parameters
- How it works
- Set up
- Running the application
- Integrating Zendesk with Event Bridge

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation Instructions

> 1. Create an AWS

### Architecture and design: How it works

> This application deploys 4

### Technology and requirements: Requirements

> AWS CLI already configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 8,131 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambdas/getFullTicket/package.json (capture: captured) — dependency clues: axios, chai, mocha
- lambdas/getSentiment/package.json (capture: captured) — dependency clues: aws-sdk, chai, mocha
- lambdas/setPriority/package.json (capture: captured) — dependency clues: axios, chai, mocha
- lambdas/setTags/package.json (capture: captured) — dependency clues: axios, chai, mocha
- lambdas/blog_resources/DemoLayer/nodejs/package.json (capture: captured) — dependency clues: axios

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 14
- Forks at capture: 2
- Last updated: 2026-04-20T11:32:54Z
- Last pushed: 2025-03-10T18:35:59Z
- Topics: automated-ticket-analysis, event-bridge, lambda, serverless, zendesk

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation)
- [README](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation/blob/master/README.md)
- [Issues](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation/issues)
- [Releases](https://github.com/aws-samples/severless-ticket-sentiment-analysis-and-automated-escalation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
