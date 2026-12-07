# GoogleCloudPlatform/genai-factory

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/genai-factory](https://github.com/GoogleCloudPlatform/genai-factory)
- Default branch: master
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/genai-factory/blob/master/README.md)
- README blob SHA: 792c7b3cab9689e73425e2ef30d7bdadbd29a75f
- README bytes captured: 7870
- README truncated at capture limit: False
- Repository ID: 982769890
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A collection of end-to-end infrastructure blueprints to deploy generative AI infrastructures in GCP, using IaC and following security best-practices.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T00:21:58+00:00

### Short excerpt (up to 300 words)

> The quickstart assumes you Works with Cloud Foundation

### README headings

- GenAI Factory
- Cloud Foundation Fabric Compatibility
- Factories
- Quickstart
- Enter your preferred factory, for example cloud-run-single
- Create the project, service accounts, and grant permissions.
- Deploy the platform services.
- Deploy the application and follow the commands in the output.
- Factories Structure
- 0-prereqs
- 1-apps
- Networking Configuration
- Credits
- Contribute

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> The quickstart assumes you

### Limitations and security: Cloud Foundation Fabric Compatibility

> Works with Cloud Foundation

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 565,591 |
| Python | 471,255 |
| Shell | 73,226 |
| Smarty | 21,769 |
| Dockerfile | 19,290 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: beautifulsoup4, click
- ge-agent-platform/1-apps/ge-license/Dockerfile (capture: captured)
- agent-runtime/1-apps/apps/adk-a2a/requirements.txt (capture: captured) — dependency clues: a2a-sdk, cloudpickle, google-adk, google-cloud-aiplatform, google-cloud-firestore, google-genai
- agent-runtime/1-apps/apps/adk/requirements.txt (capture: captured) — dependency clues: cloudpickle, google-adk, google-cloud-aiplatform, google-cloud-firestore, google-genai, opentelemetry-instrumentation-google-genai
- cloud-run-nl2sql-bq/1-apps/apps/nl2sql/Dockerfile (capture: captured)
- cloud-run-nl2sql-bq/1-apps/apps/nl2sql/pyproject.toml (capture: captured) — dependency clues: google-adk, google-cloud-bigquery, google-cloud-dataplex, google-cloud-logging, google-cloud-modelarmor, sqlglot, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 192
- Forks at capture: 40
- Last updated: 2026-11-30T12:03:52Z
- Last pushed: 2026-12-02T23:04:46Z
- Topics: ai, cloud-platform, gcp, generative-ai, google-cloud, google-cloud-platform, infrastructure-as-code, platform, security, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/genai-factory)
- [README](https://github.com/GoogleCloudPlatform/genai-factory/blob/master/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/genai-factory/issues)
- [Releases](https://github.com/GoogleCloudPlatform/genai-factory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
