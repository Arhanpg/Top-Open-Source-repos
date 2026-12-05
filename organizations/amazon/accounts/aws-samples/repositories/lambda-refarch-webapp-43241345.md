# aws-samples/lambda-refarch-webapp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/lambda-refarch-webapp](https://github.com/aws-samples/lambda-refarch-webapp)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/lambda-refarch-webapp/blob/master/README.md)
- README blob SHA: c73e04d9f7c7eb2cdbfbbf234e01e4534e5170db
- README bytes captured: 10915
- README truncated at capture limit: False
- Repository ID: 43241345
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The Web Application reference architecture is a general-purpose, event-driven, web application back-end that uses AWS Lambda, Amazon API Gateway for its business logic. It also uses Amazon DynamoDB as its database and Amazon Cognito for user management. All static content is hosted using AWS Amplify Console.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T14:07:35+00:00

### Short excerpt (up to 300 words)

> The Web Application reference README Languages:

### README headings

- Serverless Reference Architecture: Web Application
- Introduction
- Architectural Diagram
- Application Components
- Front End Application
- Back End Application (Business Logic)
- User Registration and Authentication
- Running the Example
- Generating your Github Access Token
- Using SAM and the Amplify Console to Build and Deploy the Full Stack Application
- Building the Application Step by Step
- Build the backend functions
- Package the backend
- Deploy the backend
- Testing locally (Optional)
- Updating the Front-End Application
- Deploy the frontend
- Cleaning Up the Example Resources
- Delete the CloudFormation Stack
- Delete the CloudWatch Log Groups
- SAM Template Resources
- Resources
- Notes
- Well-Architected Review
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> The Web Application reference

### Architecture and design: Serverless Reference Architecture: Web Application

> README Languages:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 28,894 |
| Shell | 2,200 |
| HTML | 1,555 |
| CSS | 818 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- todo-src/package.json (capture: captured) — dependency clues: axios, chai, mocha
- www/package.json (capture: captured) — dependency clues: axios, bootstrap, json, react, react-dom, react-router-dom, react-scripts, reactstrap
- todo-src/addTodo/package.json (capture: captured) — dependency clues: aws-embedded-metrics, aws-sdk, aws-xray-sdk-core, uuid
- todo-src/completeTodo/package.json (capture: captured) — dependency clues: aws-embedded-metrics, aws-sdk, aws-xray-sdk-core
- todo-src/deleteTodo/package.json (capture: captured) — dependency clues: aws-embedded-metrics, aws-sdk, aws-xray-sdk-core
- todo-src/getAllTodo/package.json (capture: captured) — dependency clues: aws-embedded-metrics, aws-sdk, aws-xray-sdk-core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1580
- Forks at capture: 899
- Last updated: 2026-11-27T03:58:51Z
- Last pushed: 2023-04-10T21:31:19Z
- Topics: amplify, aws, aws-lambda, dynamodb, lambda, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/lambda-refarch-webapp)
- [README](https://github.com/aws-samples/lambda-refarch-webapp/blob/master/README.md)
- [Issues](https://github.com/aws-samples/lambda-refarch-webapp/issues)
- [Releases](https://github.com/aws-samples/lambda-refarch-webapp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
