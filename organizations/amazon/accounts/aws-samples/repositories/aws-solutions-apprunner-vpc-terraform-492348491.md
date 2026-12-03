# aws-samples/aws-solutions-apprunner-vpc-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-solutions-apprunner-vpc-terraform](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform/blob/master/README.md)
- README blob SHA: dcb3719da0bd1f63b141078a1ee46bf7885022a7
- README bytes captured: 17093
- README truncated at capture limit: False
- Repository ID: 492348491
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T13:35:02+00:00

### Short excerpt (up to 300 words)

> This workshop is designed Verify the Apache Maven We shall build a Before you build the resource "aws_security_group" "db-sg" {

### README headings

- Build and deploy solutions on AWS using AWS App Runner and Amazon RDS
- Background
- Introduction
- Solution Architecture
- Security group
- VPC connector
- App Runner service
- Prerequisites
- AWS account
- Create an AWS Cloud9 environment
- Configure the AWS Cloud9 environment
- Create and attach an IAM role for your Cloud9 instance
- Configure awscli
- Verify maven is installed
- Package the application using Apache Maven
- Build and tag the Petclinic docker image
- Run Petclinic application locally
- Build the infrastructure and pipeline
- Set up SSM parameter for DB passwd
- Edit terraform variables
- Build
- Explore the stack you have built
- Explore the App Runner service
- Deploy petclinic application using the pipeline
- Set up a local git repo for the petclinic application
- Set up the remote CodeCommit repo
- Trigger the pipeline
- Test the application
- Push a change through the pipeline and re-test
- Tearing down the stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This workshop is designed

### Getting started and usage: Verify maven is installed

> Verify the Apache Maven

### Architecture and design: Solution Architecture

> We shall build a

### Technology and requirements: Prerequisites

> Before you build the

### Limitations and security: Security group

> resource "aws_security_group" "db-sg" {

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 85,529 |
| HCL | 27,439 |
| HTML | 15,414 |
| Less | 8,584 |
| Dockerfile | 1,345 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- petclinic/Dockerfile (capture: captured)
- petclinic/pom.xml (capture: captured) — dependency clues: bootstrap, cache-api, checkstyle, ehcache, git-commit-id-plugin, h2, jacoco-maven-plugin, jquery, jquery-ui, junit-jupiter-engine, junit-vintage-engine, lifecycle-mapping, maven-checkstyle-plugin, mockito-core, mockito-junit-jupiter, mysql-connector-java, nohttp-checkstyle, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-actuator
- petclinic/requirements.txt (capture: captured) — dependency clues: opentelemetry-distro, opentelemetry-propagator-aws-xray, opentelemetry-sdk-extension-aws

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 7
- Last updated: 2024-11-02T12:14:20Z
- Last pushed: 2024-08-01T21:23:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform)
- [README](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform/issues)
- [Releases](https://github.com/aws-samples/aws-solutions-apprunner-vpc-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
