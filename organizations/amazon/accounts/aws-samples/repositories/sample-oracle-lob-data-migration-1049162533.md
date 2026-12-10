# aws-samples/sample-oracle-lob-data-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-oracle-lob-data-migration](https://github.com/aws-samples/sample-oracle-lob-data-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-oracle-lob-data-migration/blob/main/README.md)
- README blob SHA: 32cdbd3ac475712df50ef2da6f7e6438cba13dd1
- README bytes captured: 17637
- README truncated at capture limit: False
- Repository ID: 1049162533
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:51:25+00:00

### Short excerpt (up to 300 words)

> For this walkthrough, complete

### README headings

- Streamlining Large Binary Object(LOB) Migration: A Kafka-Based Solution for Oracle to Amazon Aurora PostgreSQL and Amazon S3
- Technical Walkthrough
- PREREQUISITES
- Set up AWS environment
- Implementation Walkthrough
- Step 1: Clone the Repository and Set Up Environment
- Step 2: Configure VPC Settings
- Step 3: Deploy Core Infrastructure
- Step 4: Configure Amazon RDS for Oracle, Amazon MSK Connector Plugins and Kakfa Topic
- Connect to the bastion host using instance-id
- The instance-id is BastionStack.BastionStackEC2InstanceId as shown in the previous screen.
- Step 4.1: Configure Oracle Database Tables and LogMiner
- Get Oracle connection information
- Step 4.2: Create Debezium Connector Plugin Packages
- Step 4.3: Create AWS Lambda Layer for Oracle DB
- Step 4.4: Create Kafka Inbound Topic
- Step 5: Deploy Amazon MSK Connectors and AWS Lambda Function
- Testing the Solution
- Connect to the bastion host. Get <INSTANCE-ID> from the stack output.
- Step 1: Retrieve Database Connection Information
- Get Oracle connection information
- Get PostgreSQL connection information
- Step 2: Insert Sample Data into Oracle Database
- Create or edit the sample data insertion script
- Connect to Oracle and run the script
- Step 3: Check Data in PostgreSQL Database
- Connect to PostgreSQL using the retrieved credentials
- Query the replicated table
- Step 4: Check BLOB Data in Amazon S3
- List the S3 objects for the specific VISA_ID

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: PREREQUISITES

> For this walkthrough, complete

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 126,979 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: cdk-nag
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, botocore, cdk_nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-01-21T17:55:39Z
- Last pushed: 2026-07-28T06:32:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-oracle-lob-data-migration)
- [README](https://github.com/aws-samples/sample-oracle-lob-data-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-oracle-lob-data-migration/issues)
- [Releases](https://github.com/aws-samples/sample-oracle-lob-data-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
