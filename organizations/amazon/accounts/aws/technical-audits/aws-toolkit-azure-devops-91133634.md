# aws/aws-toolkit-azure-devops

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-toolkit-azure-devops
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:39:49+00:00

## Project purpose

Coverage: [](https://codecov.io/gh/aws/aws-vsts-tools)

## Why this project is used

AWS Toolkit for Azure DevOps

## Core features

- AWSCLI - Interact with the AWSCLI (Windows hosts only): AWSCLI - Interact with the AWSCLI (Windows hosts only)
  - Evidence: README.md#Highlighted Features
- AWS Powershell Module - Interact with AWS through powershell (Windows hosts only): AWS Powershell Module - Interact with AWS through powershell (Windows hosts only)
  - Evidence: README.md#Highlighted Features
- Beanstalk - Deploy ElasticBeanstalk applications: Beanstalk - Deploy ElasticBeanstalk applications
  - Evidence: README.md#Highlighted Features
- CodeDeploy - Deploy with CodeDeploy: CodeDeploy - Deploy with CodeDeploy
  - Evidence: README.md#Highlighted Features
- CloudFormation - Create/Delete/Update CloudFormation stacks: CloudFormation - Create/Delete/Update CloudFormation stacks
  - Evidence: README.md#Highlighted Features
- ECR - Push an image to an ECR repository: ECR - Push an image to an ECR repository
  - Evidence: README.md#Highlighted Features
- Lambda - Deploy from S3, .net core applications, or any other language that builds on Azure DevOps: Lambda - Deploy from S3, .net core applications, or any other language that builds on Azure DevOps
  - Evidence: README.md#Highlighted Features
- Run Pentest - Run an AWS Security Agent (now part of AWS Continuum) penetration test against a deployed endpoint and gate promotion on the findings: Run Pentest - Run an AWS Security Agent (now part of AWS Continuum) penetration test against a deployed endpoint and gate promotion on the findings
  - Evidence: README.md#Highlighted Features
- S3 - Upload/Download to/from S3 buckets: S3 - Upload/Download to/from S3 buckets
  - Evidence: README.md#Highlighted Features
- Secrets Manager - Create and retrieve secrets: Secrets Manager - Create and retrieve secrets
  - Evidence: README.md#Highlighted Features
- SQS - Send SQS messages: SQS - Send SQS messages
  - Evidence: README.md#Highlighted Features
- SNS - Send SNS messages: SNS - Send SNS messages
  - Evidence: README.md#Highlighted Features
- Systems manager - Get/set parameters and run commands: Systems manager - Get/set parameters and run commands
  - Evidence: README.md#Highlighted Features

## Technology stack

- Languages: TypeScript, PowerShell, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-securityagent, @sinonjs/fake-timers, @types/adm-zip, @types/base-64, @types/fs-extra, @types/jest, @types/js-yaml, @types/json-query, @types/mime-types, @types/node, @types/q, @types/readline-sync, @types/semver, @types/sinon, @types/sinonjs__fake-timers, @types/tmp, @types/uuid, @types/validator, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @typescript-eslint/typescript-estree, adm-zip, aws-sdk, axios, azure-devops-node-api, azure-pipelines-task-lib, base-64, esbuild, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-no-null, fs-extra, https-proxy-agent, husky, jest, jest-junit, js-yaml, json-query, mime-types, prettier, pretty-quick, readline-sync, semver, sinon, tfx-cli, tmp, ts-jest, ts-loader, ts-node, typed-rest-client, typescript, uuid, validator
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib/awsConnectionParameters.ts, src/lib/beanstalkUtils.ts, src/lib/cloudformationutils.ts, src/lib/defaultClients.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-toolkit-azure-devops/blob/master/README.md
- README SHA: 9dc28e4f6f297133a00018145428c3db77b3fce9
- Manifests: package.json, src/tasks/AWSCLI/package.json, src/tasks/AWSShellScript/package.json, src/tasks/BeanstalkCreateApplicationVersion/package.json, src/tasks/BeanstalkDeployApplication/package.json, src/tasks/CloudFormationCreateOrUpdateStack/package.json
- Sampled source files: src/lib/awsConnectionParameters.ts, src/lib/beanstalkUtils.ts, src/lib/cloudformationutils.ts, src/lib/defaultClients.ts
- Git tree state: captured
- Evidence fingerprint: 91544acf9f1311ee6433d600abf99a9f0b9c20bc96b292807ef79afba98abb16

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
