# aws/aws-dotnet-deploy

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-deploy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:36:13+00:00

## Project purpose

This repository contains the AWS Deploy Tool for .NET CLI - the opinionated tooling that simplifies deployment of .NET applications. The tool suggests the right AWS compute service to deploy your application to. It then builds and packages your application as required by the chosen compute service, generates the deployment infrastructure, deploys your application by using the appropriate deployment engine (Cloud Development Kit (CDK) or native service APIs), and displays the endpoint.

## Why this project is used

Opinionated tooling that simplifies deployment of .NET applications to AWS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML, CSS, Dockerfile, PowerShell, JavaScript, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AWS.Deploy.CLI/App.cs, src/AWS.Deploy.CLI/AWSCredentialsFactory.cs, src/AWS.Deploy.CLI/AWSUtilities.cs, src/AWS.Deploy.CLI/CloudFormation/StackEventMonitor.cs

## Setup and usage

- Getting started: The deployment tool is distributed as a .NET Tool from NuGet.org. The installation of the tool is managed with the dotnet CLI.

## Limitations and caveats

- Elastic Beanstalk backwards compatibility support: Currently, the AWS Visual Studio toolkit allows users to deploy their ASP.NET Core web applications to Elastic Beanstalk using a wizard that uses the AWS .NET SDK on the backend to perform the deployment. This process creates the necessary Elastic Beanstalk resources such as a Beanstalk Application and Beanstalk Environment using the AWS .NET SDK.
- Elastic Beanstalk backwards compatibility support: The deployment tool uses AWS CDK to perform the deployments to AWS which create a CloudFormation stack that manages all the Elastic Beanstalk resources. In addition to CloudFormation stacks, the tool supports deployments to the existing Elastic Beanstalk environments that were created using the the older version of the AWS Toolkit for Visual Studio
- Elastic Beanstalk backwards compatibility support: The deployment tool will detect existing Elastic Beanstalk environments in your AWS account and list them alongside the CloudFormation stacks. You can deploy your application to an existing Beanstalk environment and update the necessary environment settings. The deployment will be performed using the AWS .NET SDK.
- Elastic Beanstalk backwards compatibility support: Note: Deploying to existing Beanstalk Environments will not migrate your existing resources to CloudFormation. To create a new CloudFormation stack, you need to explicitly deploy your application to the new deployment target.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-deploy/blob/main/README.md
- README SHA: 9652a51ef429fd31b6dab32b61b150806b75407d
- Manifests: testapps/ConsoleAppArmDeployment/Dockerfile, testapps/ConsoleAppService/Dockerfile, testapps/ConsoleAppTask/Dockerfile, testapps/ContosoUniversityBackendService/Dockerfile, testapps/WebAppArmWithDocker/Dockerfile, testapps/WebAppNet8WithCustomDockerFile/Dockerfile
- Sampled source files: src/AWS.Deploy.CLI/App.cs, src/AWS.Deploy.CLI/AWSCredentialsFactory.cs, src/AWS.Deploy.CLI/AWSUtilities.cs, src/AWS.Deploy.CLI/CloudFormation/StackEventMonitor.cs
- Git tree state: captured
- Evidence fingerprint: ed84b7f6891e7b373c455ed6999dcb888c4c383893e47212421d87c88256d4d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
