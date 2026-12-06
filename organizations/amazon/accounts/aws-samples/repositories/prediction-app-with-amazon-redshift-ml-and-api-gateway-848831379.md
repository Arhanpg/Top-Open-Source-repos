# aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway/blob/main/README.md)
- README blob SHA: b73820c0de4c773187b0e1f2406d7711c84ff85d
- README bytes captured: 18068
- README truncated at capture limit: False
- Repository ID: 848831379
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample on how to create a machine learning prediction API based on data in Amazon Redshift

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:31:53+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt pip install -r requirements.txt

### README headings

- Prediction App with Amazon Redshift ML and API Gateway
- Architecture
- Use case / domain
- Synthetic data
- change into the script directory
- create a virtual environment (if not already done)
- activate the virtual environment
- for other shells like the fish shell, you can add ".fish" at the end of the above command
- install the dependencies
- run the script
- Deploying the solution
- Pre-requisites
- Install dependencies (if not already done)
- Bootstrap CDK environment (if not already done)
- You can optionally specify `--profile` at the end of that command if you wish to not use the default AWS profile.
- Set the environment variable for REDSHIFT_TABLE_NAME
- Deploy the infrastructure
- Setting up the Data and ML Model
- Try to test the Lambda function in the console
- Grant Permissions for Lambda IAM Role
- Replace <lambda-role-name> with the name of the IAM role assigned to your Lambda function; and <redshift-table-name> with the value of the REDSHIFT_TABLE_NAME environment variable you set before deploying the solution.
- Testing the API end-to-end
- Generic CDK instructions
- Useful commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install the dependencies

> pip install -r requirements.txt

### Technology and requirements: install the dependencies

> pip install -r requirements.txt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 16,833 |
| Python | 7,299 |
| JavaScript | 1,228 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- scripts/dataset-generation/requirements.txt (capture: captured) — dependency clues: faker, pandas

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-06-25T07:28:02Z
- Last pushed: 2024-09-05T14:26:50Z
- Topics: api-gateway, aws, cdk, cognito-user-pool, firewall, lambda, machine-learning, python3, rest-api, s3, sql, typescript, waf, webapp

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway)
- [README](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway/issues)
- [Releases](https://github.com/aws-samples/prediction-app-with-amazon-redshift-ml-and-api-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
