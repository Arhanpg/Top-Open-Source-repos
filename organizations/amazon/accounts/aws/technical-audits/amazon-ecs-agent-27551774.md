# aws/amazon-ecs-agent

- Company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-ecs-agent
- Default branch inspected: master
- Repository ID: 27551774
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build manifests and selected implementation files inspected; no build, test, runtime, provider API call, deployment, benchmark or security run executed.
- Confidence: high for documented purpose/features; medium for dependency/runtime categorization.

## Project purpose

The Amazon ECS Container Agent is the host-side component of Amazon Elastic Container Service responsible for managing containers and tasks on ECS container instances. The repository also contains ECS-Init, a systemd-based service package that starts and supervises the agent on Linux.

## Why this project is used

ECS uses the agent on each container instance to communicate with the ECS control plane, translate task state into container-runtime actions, report container/instance telemetry and provide host-level integrations needed to run ECS tasks.

## Core features

- **ECS control-plane communication:** The agent connects to ECS control-plane services and processes task manifests, state changes, updates and credential-refresh events.
- **Container lifecycle management:** The application imports its engine, Docker client and task/container APIs to coordinate task/container setup, start/stop, cleanup and state tracking.
- **Credentials and metadata integration:** The source includes EC2 Instance Metadata/credential handling and task credential providers; the README documents region, cluster and task IAM role configuration.
- **Networking and storage integrations:** Source modules include ENI attachment, ECS CNI, EBS and container storage interfaces for task resource setup.
- **Metrics, telemetry and introspection:** The agent collects task/container metrics, reports telemetry and exposes host-level introspection/Prometheus metrics endpoints.
- **Checkpoint and state persistence:** The README documents checkpointing agent state to `ECS_DATADIR` so state can survive agent restarts.
- **Cross-platform operation:** The README documents Linux and ECS-optimized Windows installation paths; ECS-Init is packaged as DEB/RPM for systemd Linux hosts.
- **ECS-Init supervision:** ECS-Init supports systemd-based startup and keeps the Amazon ECS Container Agent running.

## Technology stack

- Languages: Go, Shell, PowerShell, Makefile, Dockerfile, C
- Frameworks/libraries: Docker Engine API; AWS SDK for Go v1/v2; Amazon ECS APIs; containerd/container runtime integration; CNI/CSI integrations
- Dependencies: Go modules, aws-sdk-go, aws-sdk-go-v2 (ECS, ECR, S3, CloudWatch Logs, Secrets Manager, SSM, FSx, EC2 IMDS), Docker client, containerd, CNI plugins, CSI spec, Prometheus client model, OpenTelemetry libraries, go-systemd
- Build/package tools: Go modules (agent, ecs-agent and ecs-init modules); Make; Docker image build target `release-agent`; DEB/RPM packaging
- Runtimes: Go 1.26.0 in the inspected module manifests
- Databases/storage: Local agent checkpoint/state storage; no external application database established
- Infrastructure: Amazon ECS control plane; EC2 Instance Metadata Service; Docker daemon / container runtime; ECS-Init + systemd on Linux
- Platforms: Linux ECS container instances; ECS-optimized Windows AMI; Containerized agent image and standalone Go binary for development

## Setup and usage

- For Amazon Linux AMI hosts, the README recommends installing the ECS-Init RPM and starting the `ecs` service; non-Amazon Linux and Windows installation steps are documented separately.
- For development, clone the repository and run `make release-agent` to create a container-agent image archive; `docker load` can load the resulting image.
- A standalone Go binary can be built with `make gobuild` and run from `./out/amazon-ecs-agent`, but the README explicitly says this is not recommended for production on Linux.
- Configure cluster, region, Docker endpoint, logs, checkpointing and data directory through documented environment variables/configuration.
- README, agent/ecs-agent/ecs-init Go module manifests and selected app/config implementation files were inspected; no image build, host installation, cluster registration or container task was run.

## Limitations and caveats

- The agent is a privileged host component with access to the container runtime and instance metadata/credentials; it must be deployed only in the intended ECS host environment and protected appropriately.
- Standalone execution is documented as useful for development/easier local integration but is not recommended for production on Linux.
- The repository includes OS- and platform-specific dependencies and packaging; Linux and Windows behaviours should not be assumed identical.
- Checkpoint persistence requires the appropriate host/container volume mapping when configured.
- No container image build, host installation, ECS registration, task launch, metrics collection or failover test was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-ecs-agent/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `3e8cc2084c00762c16a0c6988533210bf43b60e2`
- Manifest(s) inspected: agent/go.mod; ecs-agent/go.mod; ecs-init/go.mod
- Selected implementation files inspected: agent/app/agent.go, agent/config/config.go
- Company/account mapping: verified in `config/company_accounts.csv`; where the upstream project itself identifies a different foundation/maintainer context, that distinction is stated above.
- This is a manual documentation/manifest and selected-source review, not an exhaustive code, build, test, security or performance audit.
