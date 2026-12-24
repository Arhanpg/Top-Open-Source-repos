# awslabs/aws-greengrass-labs-containerized-secure-tunneling

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-containerized-secure-tunneling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:19:55+00:00

## Project purpose

For details on the AWS IoT Secure Tunneling, please refer to [the documentation](https://docs.aws.amazon.com/iot/latest/developerguide/secure-tunneling.html).

## Why this project is used

For details on the AWS IoT Secure Tunneling, please refer to [the documentation](https://docs.aws.amazon.com/iot/latest/developerguide/secure-tunneling.html).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/secure_tunnel_watcher.py, build-custom.sh, get-ssh.sh

## Setup and usage

- Usage: First, build and publish the component into your AWS account.
- Usage: Second, deploy the component to your Greengrass devices.
- Usage: Third, on your local computer, use the get-ssh.sh script to create a new
- Usage: Secure Tunnel and open a local proxy to it. This requires the Docker image of
- Usage: local-proxy and Docker running on your local computer, see the script for
- Usage: detailed instructions:
- Usage: $ ./get-ssh.sh MyTestThing
- Usage: Secure Tunnel created with tunnelId: a6f53db4-6a65-4cc9-b24c-800442b166d8.

## Limitations and caveats

- Security: See CONTRIBUTING for more

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-containerized-secure-tunneling/blob/main/README.md
- README SHA: 9ddc1733d93b7443a0515740b6285151025e6b82
- Manifests: src/Dockerfile
- Sampled source files: src/secure_tunnel_watcher.py, build-custom.sh, get-ssh.sh
- Git tree state: captured
- Evidence fingerprint: 19da4d2ac4d06e076ea52d3969f2be736e46dd06d8e646e93977abded50f56e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
