# awslabs/aws-greengrass-labs-nodered-docker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-nodered-docker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:37:13+00:00

## Project purpose

This component deploys Node-RED onto a Greengrass device using the nodered/node-red container from Docker Hub. The Node-Red environment has access to all the environment variable resources set by Greengrass which allows to interact with Greengrass services and other component such as TokenExchangeServer and StreamManager. For this it uses host networking mode. If you prefer running the container with bridge networking or dedicated networking you might not be able to access external services without additional configuration of the host.

## Why this project is used

This component deploys Node-RED onto a Greengrass device using the nodered/node-red container from Docker Hub. The Node-Red environment has access to all the environment variable resources set by Greengrass which allows to interact with Greengrass services and other component such as TokenExchangeServer and StreamManager. For this it uses host networking mode. If you prefer running the container with bridge networking or dedicated networking you might not be able to access external services without additional configuration of the host.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-nodered-docker/blob/main/README.md
- README SHA: ad551808c639f32f8b5ac81c806f7f5e87154eed
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 2531cfe8e962eae2f3430c1ca35b352ffd270346eb45f33f00d1985d8b622fa0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
