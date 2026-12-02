# aws/amazon-ecs-init

- Company: Amazon Web Services
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-ecs-init
- Default branch inspected: master
- Repository ID: 27732828
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation/documentation files inspected; no builds, tests, host/network changes, EC2 API calls, task launches or deployment executed.
- Confidence: high for documented features and selected source behaviour; medium for environment compatibility.

## Project purpose

Amazon ECS Init is the host-side service and packaging project that installs, configures and supervises the Amazon ECS Agent container on an ECS container instance. It integrates the agent container with host service management, Docker and the host's ECS configuration.

## Why this project is used

ECS container instances use ECS Init to start the ECS Agent during host boot, keep the agent running, pass host configuration and credentials into the agent container, and integrate agent upgrades and service restart behaviour with the Linux host's package/service manager.

## Core features

- **ECS Agent container lifecycle:** The Go service invokes Docker operations to pull or use the ECS Agent image, create/start/stop the container and monitor the agent process/container state.
- **Host service integration:** RPM packaging installs the `ecs-init` executable, configuration and systemd service unit so the ECS Agent service can be started, stopped and supervised through systemd.
- **ECS configuration handling:** The service reads the host ECS configuration file and passes the configured cluster, region, logging, data-directory and agent options into the ECS Agent container.
- **Restart and backoff behaviour:** The repository includes backoff and retry helpers used by the supervisor path to recover from transient Docker/container/agent failures.
- **Docker daemon integration:** The host service uses the Docker client/API to inspect, create, start and monitor the ECS Agent container and related resources.
- **Volume and host resource wiring:** Packaging and service configuration provide the host paths and runtime mounts needed by the ECS Agent, including persistent ECS state/configuration and Docker communication.
- **RPM/source packaging:** The Makefile builds Go binaries, assembles source archives and produces RPM/SRPM packages for Amazon Linux host installation.
- **Development test tooling:** The Makefile includes Go unit tests, `go vet`, static checks, Docker-based test targets and mock-agent images for service lifecycle tests.

## Technology stack

- Languages: Go, Shell, Makefile, RPM spec/configuration
- Frameworks/libraries: Docker Engine API; Amazon ECS Agent container integration; systemd service management; AWS SDK packages used by agent bootstrap/config support
- Dependencies: Go Docker client library, AWS SDK for Go dependencies, go-jmespath, logrus and related logging/config libraries, vendored Go dependencies under ecs-init/vendor
- Build/package tools: Go build/go tooling; Make; RPM Build (`rpmbuild`); Docker for test images; legacy dep/vendor dependency layout
- Runtimes: Go toolchain compatible with the vendored dependency tree; Docker Engine on the ECS host; systemd on supported Linux host distributions
- Databases/storage: Local ECS agent checkpoint/configuration directories; no external database service
- Infrastructure: Linux ECS container instance; Docker daemon; Amazon ECS Agent container; ECS cluster control plane and instance IAM role
- Platforms: Amazon Linux / ECS-optimized Linux host packaging; Linux systemd service environment

## Setup and usage

- On an ECS-optimized Amazon Linux host, install the matching `amazon-ecs-init` RPM package and manage the agent service with systemd (`systemctl start ecs`, `systemctl status ecs`); use the distribution-specific installation instructions for non-ECS-optimized hosts.
- Configure `/etc/ecs/ecs.config` with the intended cluster name and any required ECS Agent environment options; ensure the host has Docker running and an instance profile/IAM role suitable for ECS registration.
- For development, run the Makefile's Go build/test targets; `make rpm` and `make srpm` use the generated source archive and rpmbuild to create package outputs.
- The systemd unit and RPM spec define host service startup and packaging; this is not the ECS Agent application itself, which is distributed as a container image and maintained in a separate repository.
- README, Makefile, Go service/command/engine sources, Docker wrapper, ECS configuration and systemd/RPM packaging files were inspected; no RPM build, service start, Docker image pull, agent registration or ECS task launch was performed.

## Limitations and caveats

- ECS Init is a privileged host service that controls Docker and launches the ECS Agent container; protect the host, Docker socket and ECS configuration because compromise can affect the container host and task credentials.
- The ECS Init package does not provide the ECS control plane or the full ECS Agent logic; it supervises the separate agent container and depends on Docker and host IAM configuration.
- Packaging and dependency management in this repository include older Go/vendor tooling; verify the exact distribution, systemd, Docker and Go versions before rebuilding or backporting.
- Service restart/backoff behaviour does not by itself guarantee that a host is healthy or correctly registered to the cluster; agent logs, ECS control-plane state and host networking still need operational monitoring.
- No build, RPM install, host service start, container pull, task launch, restart/failure injection or performance test was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-ecs-init/blob/master/README.md
- README blob SHA recorded in catalogue evidence: `3b1845ffe55d1dc4474786977936282ff2d806ff`
- Build/package metadata inspected: Makefile, packaging/amazon-linux-ami/ecs-init.spec, packaging/amazon-linux-ami/ecs.service, packaging/amazon-linux-ami/ecs.conf
- Selected source/documentation files inspected: ecs-init/ecs-init.go, ecs-init/cmd/cmd.go, ecs-init/engine/engine.go, ecs-init/docker/docker.go, ecs-init/config/common.go, Makefile, packaging/amazon-linux-ami/ecs.service, packaging/amazon-linux-ami/ecs-init.spec
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
