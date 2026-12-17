# amazon-archives/service-discovery-ecs-dns

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/service-discovery-ecs-dns
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:40:18+00:00

## Project purpose

This is no longer needed with ECS.

## Why this project is used

ARCHIVED: Service Discovery via DNS with ECS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, HTML, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: microservice-apps/calc/src/calc.go, microservice-apps/portal/src/portal.go, microservice-apps/time/src/time.go, ecssd_agent.go

## Setup and usage

- Installation: You need a private hosted zone in Route53 to register all the containers for each service.
- Installation: To create an ECS cluster with all the required configuration and the Route53 domain and the example microservices you can use the CloudFormation template.
- Installation: You should create a Lambda function to monitor the services, in case a host fails completely and the agent cannot delete the records. You can also use the Lambda function to do HTTP health checks for your containers.
- Installation: Create a role for the Lambda function, this role should have full access to Route53 (at least to the internal hosted zone), read only access to ECS, read only access to EC2 and to your VPC. The Lambda function needs to call the AWS APIs and should be added to a subnet that provides internet access via a NAT gateway and should have a security group 
- Installation: Example CloudFormation template:
- Installation: "Type": "AWS::IAM::Role",
- Installation: "AssumeRolePolicyDocument": {
- Installation: "Version" : "2012-10-17",

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/service-discovery-ecs-dns/blob/master/README.md
- README SHA: e086260ee0d15c43d732959bd9ba8ae51eddf075
- Manifests: Dockerfile, Makefile, microservice-apps/calc/Dockerfile, microservice-apps/portal/Dockerfile, microservice-apps/time/Dockerfile, vendor/github.com/go-ini/ini/Makefile
- Sampled source files: microservice-apps/calc/src/calc.go, microservice-apps/portal/src/portal.go, microservice-apps/time/src/time.go, ecssd_agent.go
- Git tree state: captured
- Evidence fingerprint: 80a7c5f9f56808e5d2cd384cf421d3c5328287e6133478f53b7de13648887d66

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
