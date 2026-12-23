# awslabs/aws-cyclone-solution

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cyclone-solution
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:08:59+00:00

## Project purpose

AWS-Cyclone-Solution is a cloud-native HPC job scheduler and resource orchestrator built for AWS customers that require large compute capacity and high scheduling throughput. Customers can deploy compute clusters that span across all AWS regions and their on-premise compute from a single control plane. They can submit jobs at high throughput to increase resource utilization and enable massive scale, even for short running jobs.

## Why this project is used

AWS-Cyclone-Solution is a cloud-native HPC job scheduler and resource orchestrator built for AWS customers that require large compute capacity and high scheduling throughput. Customers can deploy compute clusters that span across all AWS regions and their on-premise compute from a single control plane. They can submit jobs at high throughput to increase resource utilization and enable massive scale, even for short running jobs.

## Core features

- Deploy compute clusters that span all AWS regions and configure region weights for your queues: Deploy compute clusters that span all AWS regions and configure region weights for your queues
  - Evidence: README.md#Capabilities & Performance
- Use automatic region weight setting so jobs are automatically routed to regions with capacity or lower cost: Use automatic region weight setting so jobs are automatically routed to regions with capacity or lower cost
  - Evidence: README.md#Capabilities & Performance
- Leverage on-premise compute capacity with hybrid clusters: Leverage on-premise compute capacity with hybrid clusters
  - Evidence: README.md#Capabilities & Performance
- Schedule jobs at up to 12 000 transactions per second with default account limits and get up to 100 000 TPS by raising limits: Schedule jobs at up to 12 000 transactions per second with default account limits and get up to 100 000 TPS by raising limits
  - Evidence: README.md#Capabilities & Performance
- API is built to mimic both AWS Batch & IBM LSF proving a familiar user interface for users of both: API is built to mimic both AWS Batch & IBM LSF proving a familiar user interface for users of both
  - Evidence: README.md#Capabilities & Performance
- Solution provides a service like experience for resource creation and configuration via CLI: Solution provides a service like experience for resource creation and configuration via CLI
  - Evidence: README.md#Capabilities & Performance
- Run containers on AWS Batch or instances on EC2: Run containers on AWS Batch or instances on EC2
  - Evidence: README.md#Capabilities & Performance

## Technology stack

- Languages: Python, TypeScript, HTML, Shell, Dockerfile, CSS, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular/animations, @angular/cdk, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/material, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/jasmine, aiohttp, aws-cdk-lib, aws-cdk.aws-batch-alpha, awscli, bootstrap, bootstrap-icons, boto3, botocore, cdk-ecr-deployment, click, constructs, gql, jasmine-core, jsii, jsonpickle, karma, karma-chrome-launcher, karma-coverage, karma-jasmine, karma-jasmine-html-reporter, psutil, py-cpuinfo, requests, rxjs, tslib, typescript, zone.js
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cyclone-manager-ui/app/__main__.py, app.py, cyclone-manager-ui/app/__init__.py, cyclone-manager-ui/app/batch/__init__.py

## Setup and usage

- GETTING STARTED USING CLI:: All create resource commands have a guided walk-through to create resources and you can typically click through the default values to create an example deployment able to run jobs you submit using "qsub ...". Each CLI grouping and command also provides a --help section for more details.
- GETTING STARTED USING CLI:: 1. Start by creating a new host with the "hyper hosts create-host" command.
- GETTING STARTED USING CLI:: Use "hosts create-host --help" for more details. It is common to hit limits
- GETTING STARTED USING CLI:: for Elastic IPs and/or VPCs so importing a vpc can be easier. Once your host has been created the CLI will automatically load the API credentials and you can start interacting with host to configure resources. If you have multiple hosts created, use "hosts list-hosts" and "hosts
- GETTING STARTED USING CLI:: select-host " to switch between them.
- GETTING STARTED USING CLI:: 2. When you have created a new host you need to initiate your main region
- GETTING STARTED USING CLI:: first with "hyper regions init-main-region". Check deployment status of main region with "hyper regions list-regions". It is recommended to wait for the main region to be initiated before adding additional hub regions.
- GETTING STARTED USING CLI:: 3. You can also take some time to explore the CLI groupings and commands within each such as "hyper regions", "hyper clusters" & "hyper queues". All provide a list, add, update and delete command for each resource type. When you add a new resource use the list resource command to view deployment status and any error logs. If you need to update a sp

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cyclone-solution/blob/main/README.md
- README SHA: 553937699d01ea4dbf8acbb25fa06667c257f14d
- Manifests: Dockerfile, requirements.txt, cyclone-cli/requirements.txt, cyclone-cli/setup.py, example-image-build/Dockerfile, cyclone-manager-ui/web/package.json
- Sampled source files: cyclone-manager-ui/app/__main__.py, app.py
- Git tree state: captured
- Evidence fingerprint: 69d2aa6991300b586798c45905a3fbfb41fc1699ba29934ed65841d16ad45cbe

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
