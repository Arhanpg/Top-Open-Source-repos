# aws-samples/amazon-gamelift-fleetiq-with-amazon-ecs

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-gamelift-fleetiq-with-amazon-ecs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:36:32+00:00

## Project purpose

This repository contains an example solution on how to scale a fleet of game servers on Elastic Container Service and match players to game sessions using a Serverless backend. Game Sessions are managed by Amazon GameLift FleetIQ. All resources are deployed with Infrastructure as Code using CloudFormation, Serverless Application Model, Docker and bash scripts. With Amazon GameLift FleetIQ you can leverage Spot Instances with significant cost reductions compared to On-Demand Instances.

## Why this project is used

This repository contains an example solution on how to scale a fleet of game servers on Elastic Container Service and match players to game sessions using a Serverless backend. Game Sessions are managed by Amazon GameLift FleetIQ. All resources are deployed with Infrastructure as Code using CloudFormation, Serverless Application Model, Docker and bash scripts. With Amazon GameLift FleetIQ you can leverage Spot Instances with significant cost reductions compared to On-Demand Instances.

## Core features

- GameLift FleetIQ used to provision a Game Server Group. EC2 instances in the group will register to an ECS Cluster as workers: GameLift FleetIQ used to provision a Game Server Group. EC2 instances in the group will register to an ECS Cluster as workers
  - Evidence: README.md#Key Features
- Game Server Tasks deployed to the ECS Cluster by a serverless scaler service to always keep all instances fully utilized: Game Server Tasks deployed to the ECS Cluster by a serverless scaler service to always keep all instances fully utilized
  - Evidence: README.md#Key Features
- A Serverless API used for claiming game sessions from GameLift FleetIQ. Deployed with Serverless Application Model: A Serverless API used for claiming game sessions from GameLift FleetIQ. Deployed with Serverless Application Model
  - Evidence: README.md#Key Features
- CloudFormation used to deploy all infrastructure resources: CloudFormation used to deploy all infrastructure resources
  - Evidence: README.md#Key Features
- Cognito used for player identities. Requests against the API are signed with Cognito credentials: Cognito used for player identities. Requests against the API are signed with Cognito credentials
  - Evidence: README.md#Key Features
- Unity used on both server and client side. Unity server build is deployed as a Linux Docker container: Unity used on both server and client side. Unity server build is deployed as a Linux Docker container
  - Evidence: README.md#Key Features

## Technology stack

- Languages: C#, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: redis
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: UnityProject/Assets/Scripts/Server/Server.cs, BackendServices/deploy.sh, BackendServices/functions/__init__.py, BackendServices/functions/requestgamesession.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-gamelift-fleetiq-with-amazon-ecs/blob/main/README.md
- README SHA: 3cccb3faf027225b080692991636392c579eb508
- Manifests: LinuxServerBuild/Dockerfile, BackendServices/functions/requirements.txt
- Sampled source files: UnityProject/Assets/Scripts/Server/Server.cs, BackendServices/deploy.sh, BackendServices/functions/requestgamesession.py
- Git tree state: captured
- Evidence fingerprint: c0cbdd8ca2a3e813e5cff45dbcab0decfd64a64a5aa8deaad9bc4ce496ac7783

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
