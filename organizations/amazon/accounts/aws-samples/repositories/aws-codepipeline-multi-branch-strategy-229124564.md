# aws-samples/aws-codepipeline-multi-branch-strategy

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-codepipeline-multi-branch-strategy](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy/blob/master/README.md)
- README blob SHA: 3e6cf4125c484e25c685c516d2378693c0935d78
- README bytes captured: 16684
- README truncated at capture limit: False
- Repository ID: 229124564
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This blog post presents a solution for automated pipelines creation in CodePipeline when a new branch is created in a CodeCommit Repository.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T05:31:18+00:00

### Short excerpt (up to 300 words)

> One of the great Now that there are *Henrique Bueno, DevOps Consultant,

### README headings

- Multi-branch CodePipeline strategy with event-driven architecture
- Applicability
- Solution Overview
- The CreatePipeline Events rule
- EventRule to trigger LambdaPipeline lambda
- The CreatePipeline Lambda function
- Lambda for Stack Creation
- Applicability
- Implementation
- 1. Clone the repository
- Command to clone the repository
- 2. Create the prerequisite stack
- Command to create Setup stack
- 3. Copy the AWS CloudFormation template to Amazon S3
- Command that copy Template to S3 Bucket
- 4. Copy the seed.zip file to the Amazon S3 bucket
- Command to create zip file with the Buildspec folder content.
- Command that copy seed.zip file to S3 Bucket.
- 5. Create the first repository and its pipeline
- Command to create the stack with the CodeCommit repository,
- CodeBuild Projects and the Pipeline for the master branch.
- Note: Change "myapp" by the name you want.
- 6. Create the develop branch
- Configure Git Credentials using AWS CLI Credential Helper
- Clone the CodeCommit repository
- You can get the URL in the CodeCommit Console
- Create the develop branch
- For more details: https://docs.aws.amazon.com/codecommit/latest/userguide/how-to-create-branch.html
- 7. Create the first feature branch
- Create the feature-branch branch

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> One of the great

### Features and capabilities: 7. Create the first feature branch

> Now that there are

### Architecture and design: Multi-branch CodePipeline strategy with event-driven architecture

> *Henrique Bueno, DevOps Consultant,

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
- Stars at capture: 35
- Forks at capture: 41
- Last updated: 2026-08-01T11:49:42Z
- Last pushed: 2023-08-01T11:55:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy)
- [README](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy/issues)
- [Releases](https://github.com/aws-samples/aws-codepipeline-multi-branch-strategy/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
