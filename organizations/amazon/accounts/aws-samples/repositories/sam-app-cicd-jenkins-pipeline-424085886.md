# aws-samples/sam-app-cicd-jenkins-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sam-app-cicd-jenkins-pipeline](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline/blob/main/README.md)
- README blob SHA: 78519544469b655f36354c9837af7e5205d5b2cc
- README bytes captured: 6989
- README truncated at capture limit: False
- Repository ID: 424085886
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T12:57:09+00:00

### Short excerpt (up to 300 words)

> sudo yum update –y Cidr API deployed using

### README headings

- CI/CD of Serverless API using AWS SAM CLI generated Jenkins pipeline
- Product Versions
- Directory structure
- Architecture
- Pre-requisites
- Setup AWS CodeCommit repository
- Configure AWS named profile for the required {account,region} environment
- Local env setup, unit tests
- Run Unit tests
- Install Jenkins on AWS Cloud9 EC2 instance
- Add the Jenkins repo using the following command:
- Import a key file from Jenkins-CI to enable installation from the package:
- Start Jenkins as a service:
- Check the status of the Jenkins service
- Jenkins runs on port 8080 on the Cloud9 instance. From a local browser, open the Cloud9 preview url -  https://8bb.vfs.cloud9.us-west-2.amazonaws.com/
- The initial admin credentials will be availabe at /var/lib/jenkins/secrets/initialPassword
- Ensure plugins are installed - Docker, Docker Pipeline, Pipeline Steps, Cloudbees AWS Credentials
- Configure Jenkins credentials from AWS Credentials of IAM User. These will be used by Jenkins pipeline steps
- Allow Jenkins server read permissions on /var/run/docker.sock to use docker service for dind steps in Jenkins pipeline
- (Optional) Install SonarQube Scanner on AWS Cloud9 EC2 instance
- (Optional) Start SonarQube server on Amazon EC2 instance
- (Optional) Integrate Jenkins with SonarQube
- CI/CD with AWS SAM CLI generated Jenkins Pipeline
- Run 'sam pipeline bootstrap' to create required iam roles
- Create a single stage named 'Dev', use us-west-2, create a new bucket, use default profile
- For this demo only 1 stage is required. For cross-account deploy, create another stage named 'Prod' with respective params
- sam pipeline init  - To generate a Jenkins pipeline in Jenkinsfile
- The below command will generate a Jenkinsfile containing a 2-stage pipeline. For this demo, provide 'Dev' as both the 1st and 2nd stage.
- Create Jenkins Multibranch Job. Set Branch Sources = Git, Build Configuration = Jenkinsfile
- Start Pipeline Execution

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Jenkins on AWS Cloud9 EC2 instance

> sudo yum update –y

### Architecture and design: Architecture

> Cidr API deployed using

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 69,018 |
| Gherkin | 5,960 |
| Shell | 827 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cidr_management/requirements.txt (capture: captured) — dependency clues: attrs, behave, boto3, botocore, certifi, charset-normalizer, coverage, idna, iniconfig, jmespath, packaging, parse, pluggy, py, pyparsing, pytest, python-dateutil, requests, s3transfer, six

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-02-04T23:06:44Z
- Last pushed: 2024-07-06T01:24:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline)
- [README](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline/issues)
- [Releases](https://github.com/aws-samples/sam-app-cicd-jenkins-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
