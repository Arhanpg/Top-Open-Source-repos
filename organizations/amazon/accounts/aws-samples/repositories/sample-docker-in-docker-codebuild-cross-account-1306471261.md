# aws-samples/sample-docker-in-docker-codebuild-cross-account

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-docker-in-docker-codebuild-cross-account](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account/blob/main/README.md)
- README blob SHA: f785e1c2ab3a32a7daf863cdaa5f6577783854f3
- README bytes captured: 15003
- README truncated at capture limit: False
- Repository ID: 1306471261
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:26:00+00:00

### Short excerpt (up to 300 words)

> AWS CLI configured with CodeBuild runs in **privileged

### README headings

- Docker-in-Docker on AWS CodeBuild — Cross-Account Pattern
- Problem
- Solution
- Architecture
- Project Structure
- Prerequisites
- Deployment
- 1. Deploy Base Image Factory (Account 1)
- Edit terraform.tfvars with your values (region, repo URLs, cross_account_ids, github_token)
- 2. Authorize CodeConnections for Account 1
- 3. Deploy Application Builder (Account 2) — First pass
- Edit terraform.tfvars (account1_id, account1_project_name, repo URLs, github_token)
- 4. Authorize CodeConnections for Account 2
- 5. Deploy Application Builder — Second pass (creates webhooks)
- 5b. (Optional) Configure GitLab Self-Managed
- In terraform.tfvars for both accounts, set:
- gitlab_self_managed_url = "https://your-gitlab-instance.com/group/project"
- gitlab_self_managed_group = "your-group-path"
- gitlab_self_managed_project = "your-project-path"
- 6. Push source code
- Clone and push to Base Image Factory repo (GitHub)
- Wait for Account 1 build to succeed (base image must exist in ECR first)
- Clone and push to Application Builder repo (GitHub)
- Base Image Factory (GitLab)
- Application Builder (GitLab)
- Git Provider Support
- Configuration
- Base Image Factory (`terraform-base-image/terraform.tfvars`)
- Application Builder (`terraform-app-builder/terraform.tfvars`)
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> CodeBuild runs in **privileged

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 67,536 |
| Python | 2,649 |
| Dockerfile | 2,076 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- repo-content/repo-app-builder/Dockerfile (capture: captured)
- repo-content/repo-app-builder/requirements.txt (capture: captured) — dependency clues: flask
- repo-content/repo-base-image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-30T04:26:21Z
- Last pushed: 2026-07-22T09:58:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account)
- [README](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account/issues)
- [Releases](https://github.com/aws-samples/sample-docker-in-docker-codebuild-cross-account/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
