# Amazon ECS Container Agent — Container Lifecycle Agent for ECS

- **Company association:** Amazon / AWS
- **Upstream:** [aws/amazon-ecs-agent](https://github.com/aws/amazon-ecs-agent)
- **Default branch inspected:** `master`
- **Review status:** Manual README review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/aws/amazon-ecs-agent/blob/master/README.md)

## What the repository is about

The Amazon ECS Container Agent is a component of Amazon Elastic Container Service responsible for managing containers on behalf of ECS. The repository also contains ECS-Init, a systemd-based service that supports the agent and keeps it running on Linux systems that use systemd.

This is an infrastructure component for ECS container instances, not an application framework for building container images.

## Why operators use it

The agent runs on an ECS container instance and communicates with the ECS service to manage the containers and tasks assigned to that instance. ECS-Init provides a service-management and packaging path for supported Linux environments.

## Core features documented upstream

1. **ECS container management:** agent component responsible for managing containers on behalf of Amazon ECS.
2. **ECS-Init service support:** systemd-based service to support and keep the agent running.
3. **Linux packaging:** repository includes packaging for deb and rpm formats.
4. **Amazon Linux installation:** README documents installing `ecs-init` from the Amazon Linux package repository and starting the service.
5. **Windows installation path:** ECS Optimized Windows AMI includes the ECSTools PowerShell module for initializing the agent as a Windows service.
6. **Agent configuration:** README describes environment variables for cluster name, reserved ports, authentication, AWS region, Docker host and logging.
7. **Build and development modes:** can be built as a Docker image or a standalone Go binary for development and integration work.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Main implementation language | Go (GitHub language statistics for the repository) |
| Linux service manager | systemd via ECS-Init |
| Container runtime interface | Docker host/socket configuration is documented |
| Packaging | deb and rpm |
| Build | Make targets, including `release-agent` and `gobuild` |
| Windows support path | PowerShell / ECSTools on ECS Optimized Windows AMI |
| Deployment context | Amazon ECS container instances |

## Operational considerations

The README says that running the standalone Go binary outside Docker on Linux is not recommended for production, although it can help development or integration with Go tools. The supported installation path depends on the target AMI and operating system; operators should follow the current ECS documentation rather than copying commands between Linux and Windows environments.

## Practical fit

The repository is relevant to engineers working on ECS container-instance internals, custom ECS agent builds, agent configuration, Linux packaging or Windows ECS-optimized AMIs. Most application teams should consume ECS through its managed service and documented AMI workflows rather than modify the agent.

## Review boundary

This brief is based on the upstream README and GitHub language statistics. The Go implementation, ECS-Init scripts, integration tests and release pipeline were not exhaustively inspected or executed.

## Upstream references

- [Repository](https://github.com/aws/amazon-ecs-agent)
- [README](https://github.com/aws/amazon-ecs-agent/blob/master/README.md)
- [Amazon ECS Agent documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_agent.html)
