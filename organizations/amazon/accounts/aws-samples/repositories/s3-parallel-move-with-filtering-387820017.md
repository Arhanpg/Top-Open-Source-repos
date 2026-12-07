# aws-samples/s3-parallel-move-with-filtering

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/s3-parallel-move-with-filtering](https://github.com/aws-samples/s3-parallel-move-with-filtering)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/s3-parallel-move-with-filtering/blob/main/README.md)
- README blob SHA: 0821a1bd01adf60c6e6414201be51d8da6ca5608
- README bytes captured: 1894
- README truncated at capture limit: False
- Repository ID: 387820017
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A Spark Java application that can be used to move large amounts of S3 Objects in parallel from one S3 location to another by specifying source and target buckets and prefixes. The application leverages Java multithreading to speed up the process of moving the objects. The user can also specify a series of filters on the objects to be moved, such as filters on object title and size.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T23:17:10+00:00

### Short excerpt (up to 300 words)

> A Spark Java application that can be used to move large amounts of S3 Objects in parallel from one S3 location to another by specifying

### README headings

- Spark Java Application For Moving S3 Objects In Parallel With Filtering
- Building
- set the aws region and the aws profile (profile is set in ~/.aws/credentials)
- Contributors
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Spark Java Application For Moving S3 Objects In Parallel With Filtering

> A Spark Java application that can be used to move large amounts of S3 Objects in parallel from one S3 location to another by specifying

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 102,951 |
| Shell | 814 |
| Dockerfile | 154 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pom.xml (capture: captured) — dependency clues: S3ParallelMove, activation, aws-java-sdk-dynamodb, aws-java-sdk-glue, aws-java-sdk-iam, aws-java-sdk-lambda, aws-java-sdk-s3, aws-java-sdk-sns, aws-java-sdk-sqs, aws-java-sdk-ssm, aws-java-sdk-sts, aws-lambda-java-core, aws-lambda-java-events, commons-httpclient, commons-io, commons-lang3, gson, guava, guice, hamcrest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-01-22T00:57:44Z
- Last pushed: 2023-07-25T06:44:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/s3-parallel-move-with-filtering)
- [README](https://github.com/aws-samples/s3-parallel-move-with-filtering/blob/main/README.md)
- [Issues](https://github.com/aws-samples/s3-parallel-move-with-filtering/issues)
- [Releases](https://github.com/aws-samples/s3-parallel-move-with-filtering/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
