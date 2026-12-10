# aws-samples/sample-nitro-enclaves-attestation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nitro-enclaves-attestation](https://github.com/aws-samples/sample-nitro-enclaves-attestation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nitro-enclaves-attestation/blob/main/README.md)
- README blob SHA: 9c3898a4875be9af32401a54d0417c61ae739c87
- README bytes captured: 14774
- README truncated at capture limit: False
- Repository ID: 1151492550
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:21:01+00:00

### Short excerpt (up to 300 words)

> **On your EC2 instance, ┌─────────────────────────────────────────────────────────────┐ │ AWS Nitro See CONTRIBUTING for more

### README headings

- AWS Nitro Enclaves Attestation Demo
- 📋 What This Demo Does
- 🏗️ Architecture
- vsock Communication Flow
- 📁 Project Structure
- 🚀 Prerequisites
- 1. Launch and Connect to EC2 Instance
- 2. Install Docker and Nitro Enclaves CLI
- Install Nitro Enclaves CLI and development tools
- Add current user to necessary groups
- Exit SSH session
- Reconnect via SSH
- 3. Start and Verify Docker Service
- Check Docker service status
- Should show "active (running)"
- If not running, start Docker:
- Enable Docker to start on boot
- Verify Docker is working
- Verify you can run Docker without sudo (after adding user to docker group)
- 4. Configure Nitro Enclaves Allocator
- Edit allocator configuration
- Set:
- memory_mib: 1024
- cpu_count: 1
- Restart service
- 5. Verify Setup
- Check Nitro Enclaves allocator is running
- Verify enclave resources are allocated
- Check for any running enclaves (should be empty initially)
- Should return empty list []

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 2. Install Docker and Nitro Enclaves CLI

> **On your EC2 instance,

### Architecture and design: 🏗️ Architecture

> ┌─────────────────────────────────────────────────────────────┐ │ AWS Nitro

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 40,367 |
| Shell | 8,012 |
| Dockerfile | 618 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- client/requirements.txt (capture: captured) — dependency clues: cbor2, cryptography
- server/Dockerfile (capture: captured)
- server/requirements.txt (capture: captured) — dependency clues: cbor2, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-08-17T22:15:17Z
- Last pushed: 2026-03-23T20:25:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nitro-enclaves-attestation)
- [README](https://github.com/aws-samples/sample-nitro-enclaves-attestation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nitro-enclaves-attestation/issues)
- [Releases](https://github.com/aws-samples/sample-nitro-enclaves-attestation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
