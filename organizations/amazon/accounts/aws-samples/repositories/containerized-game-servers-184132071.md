# aws-samples/containerized-game-servers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/containerized-game-servers](https://github.com/aws-samples/containerized-game-servers)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/containerized-game-servers/blob/master/README.md)
- README blob SHA: 1e5aabc4a5d68ecd94d072d6c684728b4518dbe4
- README bytes captured: 6620
- README truncated at capture limit: False
- Repository ID: 184132071
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Demonstrate game-server related deployment methods on EKS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T12:13:52+00:00

### Short excerpt (up to 300 words)

> Each sample follows the Most samples assume: An

### README headings

- Containerized Game Servers on Amazon EKS
- Architecture
- Quick start
- 1. Clone
- 2. Make sure the prerequisites below are in place (EKS cluster with Karpenter,
- AWS CLI, CDK v2, Docker buildx, kubectl, envsubst).
- 3. For GitHub-sourced pipelines, create an AWS CodeConnections connection to
- GitHub, then authorize it once in the console (Developer Tools > Settings >
- Connections). No personal access token needed. Note the returned ARN.
- 4. Pick a sample and build its images into your ECR (example: supertuxkart).
- Set the environment variables documented in the sample's README, then:
- 5. Deploy to your cluster (manifests are rendered with envsubst):
- Samples
- Common prerequisites
- How the samples are structured
- Contributing and license

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Each sample follows the

### Technology and requirements: Common prerequisites

> Most samples assume: An

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C | 19,934,012 |
| Objective-C | 179,632 |
| C++ | 158,498 |
| Python | 121,625 |
| CMake | 77,488 |
| Shell | 73,702 |
| TypeScript | 67,876 |
| M | 18,628 |
| Less | 17,102 |
| Go | 10,348 |
| Dockerfile | 8,542 |
| HTML | 4,994 |
| Makefile | 3,718 |
| JavaScript | 2,707 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- spot-sig-handler/Dockerfile (capture: captured)
- craft/auth/Dockerfile (capture: captured)
- craft/auth/requirements.txt (capture: captured) — dependency clues: Django, django-postgres-extra, django-sslserver, psycopg2, pytz
- udp-nlb-sample/nginx-static-sidecar/Dockerfile (capture: captured)
- udp-nlb-sample/stk/Dockerfile (capture: captured)
- craft/client/base-image-arm64v8-python3/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 40
- Forks at capture: 23
- Last updated: 2026-08-10T03:16:34Z
- Last pushed: 2026-08-10T23:49:35Z
- Topics: agones, game, game-development, game-server, kubernetes

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/containerized-game-servers)
- [README](https://github.com/aws-samples/containerized-game-servers/blob/master/README.md)
- [Issues](https://github.com/aws-samples/containerized-game-servers/issues)
- [Releases](https://github.com/aws-samples/containerized-game-servers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
