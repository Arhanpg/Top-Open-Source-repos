# aws-samples/aws-network-apis-poc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-network-apis-poc](https://github.com/aws-samples/aws-network-apis-poc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-network-apis-poc/blob/main/README.md)
- README blob SHA: 405ec116cc68e3feb1fd01a339f5ac44c2cb65c6
- README bytes captured: 5521
- README truncated at capture limit: False
- Repository ID: 575987817
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Network APIs POC

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T10:56:50+00:00

### Short excerpt (up to 300 words)

> curl \ -d '@config/purpose_config.json' You can either execute See CONTRIBUTING for more

### README headings

- Developer Kit
- Step 1: Deploy a publicly accessible EC2 instance to a Wavelength Zone
- Bastion Host Setup
- On the Local Machine
- Update your ~/.ssh/config with the following
- [Optional] Clean your ssh-add keys
- Add the KEY-PAIR to your SSH keys
- Confirm the KEY-PAIR was added
- Connect to the bastion host
- On the Bastion Host
- Connect to the private EC2 Instances
- Useful commands
- Step 2: Deploy an publicly accessible EC2 instance to a Region
- Step 3: Run a JWKS Server on the EC2 instance in the Region
- Step 4: Run the Developer Kit
- Usage
- Purposes
- Create a Purpose
- Get a Purpose
- Delete a Purpose
- Apps
- Create a App
- Get a App
- Delete a App
- QoD Sessions
- Create a QoD Session
- Get a QoD Session
- Delete a QoD Session
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Create a Purpose

> curl \ -d '@config/purpose_config.json'

### Getting started and usage: Usage

> You can either execute

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 15,117 |
| Python | 14,014 |
| Shell | 2,123 |
| Dockerfile | 630 |
| Makefile | 433 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- developer-kit/Dockerfile (capture: captured)
- developer-kit/Makefile (capture: captured)
- developer-kit/requirements.txt (capture: captured) — dependency clues: Flask, Jinja2, MarkupSafe, PyJWT, Werkzeug, certifi, cffi, charset-normalizer, click, cryptography, idna, itsdangerous, pycparser, python-dotenv, requests, urllib3
- jwks-server/Dockerfile (capture: captured)
- jwks-server/Makefile (capture: captured)
- jwks-server/requirements.txt (capture: captured) — dependency clues: Flask, Jinja2, MarkupSafe, Werkzeug, click, itsdangerous

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-01-22T00:53:38Z
- Last pushed: 2024-01-11T20:30:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-network-apis-poc)
- [README](https://github.com/aws-samples/aws-network-apis-poc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-network-apis-poc/issues)
- [Releases](https://github.com/aws-samples/aws-network-apis-poc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
