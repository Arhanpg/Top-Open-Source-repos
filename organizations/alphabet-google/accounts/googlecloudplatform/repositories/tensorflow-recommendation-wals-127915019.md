# GoogleCloudPlatform/tensorflow-recommendation-wals

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/tensorflow-recommendation-wals](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals)
- Default branch: master
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals/blob/master/README.md)
- README blob SHA: 658e9d8bf69c0e50bb3ec87bb763d3da441321a7
- README bytes captured: 11333
- README truncated at capture limit: False
- Repository ID: 127915019
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An end-to-end solution for website article recommendations based on Google Analytics data.  Uses WALS matrix-factorization in TensorFlow, trained on Cloud ML Engine.  Recommendations served with App Engine Flex and Cloud Endpoints.  Orchestration is performed using Airflow on Cloud Composer.  See the solution tutorials at:

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T18:48:55+00:00

### Short excerpt (up to 300 words)

> This project assumes Python

### README headings

- Recommendations on GCP with TensorFlow 1.x and WALS
- Before you begin
- Installation
- Option 1: Use Google Cloud Shell
- Option 2: Run Locally in Linux or Mac OS X
- Install Miniconda 2
- Upload sample data to BigQuery
- Install WALS model training package and model data
- Install the recserve endpoint
- Deploy the Airflow service
- Option 1 (recommended): Use Cloud Composer
- Option 2: Create an Airflow cluster running on GKE
- Usage
- rec_serve endpoint service
- Airflow
- Option 1 (Cloud Composer)
- Option 2 (GKE)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Miniconda 2

> This project assumes Python

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 107,028 |
| Jupyter Notebook | 23,296 |
| Shell | 15,503 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: google-api-python-client, google-cloud-storage, google-compute-engine, oauth2client, pyyaml, retrying, sh
- app/requirements.txt (capture: captured) — dependency clues: flask, google-cloud-storage, gunicorn, numpy, pandas
- wals_ml_engine/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 160
- Forks at capture: 97
- Last updated: 2026-11-09T00:17:33Z
- Last pushed: 2020-06-11T21:30:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals)
- [README](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals/blob/master/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals/issues)
- [Releases](https://github.com/GoogleCloudPlatform/tensorflow-recommendation-wals/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
