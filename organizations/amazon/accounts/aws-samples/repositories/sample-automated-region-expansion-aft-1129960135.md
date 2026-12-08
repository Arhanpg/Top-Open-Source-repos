# aws-samples/sample-automated-region-expansion-aft

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-region-expansion-aft](https://github.com/aws-samples/sample-automated-region-expansion-aft)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-region-expansion-aft/blob/main/README.md)
- README blob SHA: 686f212b6591bb84114223cc48adb1ce644c3ab9
- README bytes captured: 23656
- README truncated at capture limit: False
- Repository ID: 1129960135
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:09:59+00:00

### Short excerpt (up to 300 words)

> flowchart TD A["Custom Fields<br/>Parameter This pattern implements **centralized flowchart TD A["Custom Fields<br/>Parameter **Role**: Account-specific business logic

### README headings

- AFT Dynamic Region Expansion Framework
- Architecture Overview
- Directory Structure
- Recommended Directory Layout
- **Key Design Principles**
- The Problem: Hardcoded Region Providers
- **Traditional AFT Challenge**
- Traditional approach - STATIC and INFLEXIBLE
- Adding eu-west-1 requires:
- 1. New provider block
- 2. New module call
- 3. Module updates
- 4. Extensive testing
- **The Pain Points**
- The Solution: Dynamic Region Expansion
- **Jinja-Powered Dynamic Generation**
- **Key Benefits**
- How Jinja Eliminates Hardcoded Providers
- **Template-to-Terraform Generation Process**
- **Step 1: AFT Pipeline Triggers**
- **Step 2: Dynamic Provider Generation**
- **Step 3: Dynamic Module Generation**
- **Key Advantages**
- Complexity Shielding Architecture
- **The Core Design Principle: Simple Jinja, Complex Modules**
- **Traditional Problem: Complex Jinja Templates**
- **This Framework's Solution: Simple Jinja, Smart Wrappers**
- **Three-Layer Complexity Management**
- **Layer 1: Jinja Templates** (`aft-main.jinja`)
- **Layer 2: Account Wrappers** (`modules/account-tf-wrapper/security/`)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> flowchart TD A["Custom Fields<br/>Parameter

### Features and capabilities: **Business Functionality**

> This pattern implements **centralized

### Architecture and design: Architecture Overview

> flowchart TD A["Custom Fields<br/>Parameter

### Limitations and security: **Layer 2: Account Wrappers** (`modules/account-tf-wrapper/security/`)

> **Role**: Account-specific business logic

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 40,198 |
| Jinja | 2,902 |
| Shell | 1,281 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- demo/requirements.txt (capture: captured) — dependency clues: boto3, botocore, jinja2
- SECURITY/api_helpers/python/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-03-24T22:57:25Z
- Last pushed: 2026-01-09T18:45:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-region-expansion-aft)
- [README](https://github.com/aws-samples/sample-automated-region-expansion-aft/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-region-expansion-aft/issues)
- [Releases](https://github.com/aws-samples/sample-automated-region-expansion-aft/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
