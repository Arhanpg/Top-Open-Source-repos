# aws-samples/sample-lza-automated-resource-tagging

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lza-automated-resource-tagging](https://github.com/aws-samples/sample-lza-automated-resource-tagging)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lza-automated-resource-tagging/blob/main/README.md)
- README blob SHA: 2adc96003af9f72ede6cb8f4144ef13e8f162624
- README bytes captured: 31674
- README truncated at capture limit: False
- Repository ID: 1173747289
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Automated resource tagging for AWS Control Tower environments using Landing Zone Accelerator. Applies cost allocation and governance tags to new resources via EventBridge + Lambda, with optional retroactive backfill for existing resources. Supports 30+ resource types with per-account tag customization.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:00:50+00:00

### Short excerpt (up to 300 words)

> This sample adapts the Control Tower organization trail AWS Control Tower deployed This CloudFormation template is

### README headings

- Automated Resource Tagging for Landing Zone Accelerator on AWS
- Table of Contents
- Overview
- Tagging Governance on AWS — A Layered Approach
- When to Use This Solution
- Ideal Use Cases
- When SCPs + AWS Config May Be a Better Fit
- Recommended: Combine Both
- Architecture
- Retroactive backfill (optional)
- Supported Resource Types
- Auto-Tagged Metadata
- Prerequisites
- Deployment
- Step 1: Copy the template
- Step 2: Configure deployment targets
- Option A: Per-Account Deployment (cloudFormationStacks)
- Option B: Per-OU Deployment (cloudFormationStackSets)
- Step 3: Push and trigger the pipeline
- Onboarding New Accounts
- Retroactive Tagging of Existing Resources
- Three Tagging Stages
- How the backfill works
- Stage 2: Initial backfill (tag existing untagged resources)
- Stage 3: Updating tag values on existing resources
- Verifying results
- Cleanup (optional)
- Complementary: AWS Tag Editor
- Parameters
- LZA Compatibility Notes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample adapts the

### Architecture and design: Architecture

> Control Tower organization trail

### Technology and requirements: Prerequisites

> AWS Control Tower deployed

### Limitations and security: LZA Compatibility Notes

> This CloudFormation template is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-11-30T03:13:37Z
- Last pushed: 2026-04-22T19:05:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lza-automated-resource-tagging)
- [README](https://github.com/aws-samples/sample-lza-automated-resource-tagging/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lza-automated-resource-tagging/issues)
- [Releases](https://github.com/aws-samples/sample-lza-automated-resource-tagging/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
