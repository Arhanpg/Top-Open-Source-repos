# GoogleCloudPlatform/terraform-google-enterprise-datamesh

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/terraform-google-enterprise-datamesh](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh/blob/main/README.md)
- README blob SHA: 1e6f781460f5b3afcc4cedb2d0b2cf36fd99281b
- README bytes captured: 32701
- README truncated at capture limit: False
- Repository ID: 879901546
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T19:43:56+00:00

### Short excerpt (up to 300 words)

> This documentation describes the process to configure and deploy Data Mesh into your organization. For the purposes of this guide, it is suggested to keep

### README headings

- Data-Mesh
- Dependencies
- IAM
- Software
- Cloud SDK configurations
- Directory layout and Terraform initialization
- Update gcloud terraform vet policies
- 0. Bootstrap
- 1. Org
- 2. Environments
- 3. Networks - Dual Shared VPC
- Additional changes
- 4. Projects
- 5-App-infra

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Data-Mesh

> This documentation describes the process to configure and deploy Data Mesh into your organization. For the purposes of this guide, it is suggested to keep

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 870,917 |
| Python | 687,660 |
| HTML | 181,882 |
| Shell | 81,500 |
| Dockerfile | 7,913 |
| Open Policy Agent | 7,200 |
| Makefile | 7,016 |
| Go | 4,762 |
| CSS | 1,366 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- 4-projects/Makefile (capture: captured)
- 5-app-infra/8-data-domain-1-ingest/Makefile (capture: captured)
- 5-app-infra/3-artifact-publish/python/requirements.txt (capture: captured) — dependency clues: apache-beam, google-cloud-dlp, google-cloud-secret-manager, tink
- 5-app-infra/6-service-catalog-solutions/helpers/csv-enc-emulator/requirements.txt (capture: captured) — dependency clues: google-cloud-secret-manager, tink
- 5-app-infra/6-service-catalog-solutions/helpers/pubsub-job-emulator/requirements.txt (capture: captured) — dependency clues: google-cloud-pubsub, google-cloud-secret-manager, tink
- 5-app-infra/8-data-domain-1-ingest/helpers/csv-enc-emulator/requirements.txt (capture: captured) — dependency clues: google-cloud-secret-manager, tink

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 13
- Forks at capture: 8
- Last updated: 2026-10-27T12:52:06Z
- Last pushed: 2026-06-17T00:25:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh)
- [README](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh/issues)
- [Releases](https://github.com/GoogleCloudPlatform/terraform-google-enterprise-datamesh/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
