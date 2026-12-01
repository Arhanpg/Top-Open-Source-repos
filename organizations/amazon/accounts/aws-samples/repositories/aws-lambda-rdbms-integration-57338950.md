# aws-samples/aws-lambda-rdbms-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-lambda-rdbms-integration](https://github.com/aws-samples/aws-lambda-rdbms-integration)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-lambda-rdbms-integration/blob/master/README.md)
- README blob SHA: 405a812b8dc7c1fded4130861ca57ddfb9bf8e55
- README bytes captured: 32755
- README truncated at capture limit: False
- Repository ID: 57338950
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Integrating AWS Lambda with EC2 hosted Relational Databases

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T20:50:18+00:00

### Short excerpt (up to 300 words)

> 1. Make sure your

### README headings

- From SQL to Microservices: Integrating AWS Lambda with Relational Databases
- Part 1 - Set up SQL-to-Lambda interface
- Create a test function in Lambda
- Create IAM EC2 Instance Role
- Create database on EC2 instance using the IAM role
- Oracle Setup
- Step 1: LambdaInvoke java class
- Step 2: User-defined functions
- PostgreSQL Setup
- Step 1: Prerequisites
- Step 2: User-defined functions
- Part 2 - Example Use Cases
- Instrumentation: Monitor and Alert with Amazon CloudWatch
- Outbound Streaming: Synchronize Updates to Amazon Redshift
- Access External Data Example - Read From a Kinesis Stream
- Incremental modernization
- Frequently asked questions
- What happens if the Lambda function fails?
- How does it perform?
- Can I restrict user access?
- Can my Lambda functions read or update the database directly?
- How do I handle JSON formatted input and output?
- Can Lambda functions handle batches, multi-row input or output?
- Can’t I call AWS services, such as CloudWatch or Firehose, directly from the database function, without needing a Lambda function in the middle?
- Will the same technique work on other databases, such as MySQL or MS SQL Server?
- Does this approach work on Amazon RDS databases?
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Step 1: Prerequisites

> 1. Make sure your

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 6,198 |
| Java | 2,606 |
| PLpgSQL | 1,408 |
| CMake | 626 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- oracle/pom.xml (capture: captured) — dependency clues: aws-java-sdk, aws-rdbmsinteg, maven-shade-plugin
- mysql/src/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 42
- Forks at capture: 12
- Last updated: 2026-10-27T17:37:03Z
- Last pushed: 2016-05-05T19:05:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-lambda-rdbms-integration)
- [README](https://github.com/aws-samples/aws-lambda-rdbms-integration/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-lambda-rdbms-integration/issues)
- [Releases](https://github.com/aws-samples/aws-lambda-rdbms-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
