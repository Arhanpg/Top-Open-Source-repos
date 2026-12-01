# aws-samples/aws-glue-connector-google-spreadsheet

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-glue-connector-google-spreadsheet](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet/blob/main/README.md)
- README blob SHA: bc2fa84d8f3a3917bc0359b8fc38da8db0ab0d77
- README bytes captured: 16641
- README truncated at capture limit: False
- Repository ID: 595440987
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T15:54:25+00:00

### Short excerpt (up to 300 words)

> This repository provides a service = build('sheets', 'v4',

### README headings

- Import Google Spreadsheets Data into Amazon S3 Files
- Motivation
- Architecture
- Project steps
- Create Google Service Account
- Create an Amazon S3 bucket
- Store Credentials in AWS Secrets Manager
- Setup AWS IAM Role for AWS Glue, AWS Secrets Manager, and Amazon S3
- Create Glue Python Shell Job (Glue Interface)
- start your logging session
- Collect your script variables
- convert param to boolean
- Method to save data in Amazon S3 Bucket
- Retrieve credentials from AWS Secrets Manager
- replace this value with your secret name
- Create credentials object with google.oauth2.
- Use those scopes for to connect to Google Drive.
- More information:
- https://google-auth.readthedocs.io/en/master/reference/google.oauth2.service_account.html
- Open connection with googleapiclient and create object connection.
- More information: https://developers.google.com/sheets/api/quickstart/python
- Read google object
- More information:
- https://developers.google.com/sheets/api/reference/rest/v4/spreadsheets.values/get
- save data into a dataframe
- Create Glue Python Shell Job (AWS CLI)
- Navigate to your python script in S3. Create a new bucket or reuse the existent one.
- Chose a your strategy for the TempDir location in --default-arguments
- Run the Job
- Clean up

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Motivation

> This repository provides a

### Getting started and usage: More information: https://developers.google.com/sheets/api/quickstart/python

> service = build('sheets', 'v4',

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 5,405 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: awswrangler, boto3, fastparquet, google-api-python-client, google-auth-httplib2, google-auth-oauthlib, json, pandas

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2025-07-14T23:51:47Z
- Last pushed: 2023-03-22T02:47:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet)
- [README](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet/issues)
- [Releases](https://github.com/aws-samples/aws-glue-connector-google-spreadsheet/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
