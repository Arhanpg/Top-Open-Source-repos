# aws/amazon-ecs-cluster-state-service

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ecs-cluster-state-service
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:11:26+00:00

## Project purpose

The amazon-ecs-cluster-state-service consumes events from a stream of all changes to containers and instances across your Amazon ECS clusters, persists the events in a local data store, and provides APIs (e.g., search, filter, list, etc.) that enable you to query the state of your cluster so you can respond to changes in real-time. The amazon-ecs-cluster-state-service utilizes etcd as the data store to track your Amazon ECS cluster state locally, and it also manages any drift in state by periodically reconciling state with Amazon ECS.

## Why this project is used

Materialized local view of your ECS cluster state built on top of the Amazon ECS event stream.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, Gherkin, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, canary/pkg/cmd/options.go, canary/pkg/logger/logger.go, canary/pkg/wrappers/awssession.go

## Setup and usage

- Usage: We provide an AWS CloudFormation template to set up the necessary prerequisites for the amazon-ecs-cluster-state-service. After the prerequisites are ready, you can launch the amazon-ecs-cluster-state-service via the Docker compose file, if you prefer. For more information, see the the Deployment Guide.
- Usage: To launch the amazon-ecs-cluster-state-service manually, use the following steps.
- Quick Start - Launching the amazon-ecs-cluster-state-service: The amazon-ecs-cluster-state-service is provided as a Docker image for your convenience. You can launch it with the following code. Use appropriate values for AWS_REGION, etcd IP, and port and queue names.
- Quick Start - Launching the amazon-ecs-cluster-state-service: docker run -e AWS_REGION=us-west-2 \
- Quick Start - Launching the amazon-ecs-cluster-state-service: AWS_PROFILE=default \
- Quick Start - Launching the amazon-ecs-cluster-state-service: -v /tmp/css-logs:/var/output/logs \
- Quick Start - Launching the amazon-ecs-cluster-state-service: amazon-ecs-cluster-state-service:0.3.0 \
- Quick Start - Launching the amazon-ecs-cluster-state-service: --etcd-endpoint $ETCD_IP:$ETCD_PORT \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-ecs-cluster-state-service/blob/master/README.md
- README SHA: 9a08c95c4ee60b74065cd15483bf90330c734f33
- Manifests: Makefile, canary/Makefile, misc/certs/Dockerfile, vendor/google.golang.org/grpc/Makefile, vendor/github.com/go-ini/ini/Makefile, vendor/github.com/gucumber/gucumber/Makefile
- Sampled source files: main.go, canary/pkg/cmd/options.go, canary/pkg/logger/logger.go, canary/pkg/wrappers/awssession.go
- Git tree state: captured
- Evidence fingerprint: fdfa3f753d50b248a53bdd89ab67ffdceb41e5026b6af48bb1c71fa0c5bc6128

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
