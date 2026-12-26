# GoogleCloudPlatform/covid-19-open-data

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/covid-19-open-data
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:00:51+00:00

## Project purpose

Please refer to the official site for this repository for visualizations and other relevant information: https://health.google.com/covid-19/open-data/

## Why this project is used

Datasets of daily time-series data related to COVID-19 for over 20,000 distinct locations around the world.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, PyYAML, Scrapy, Unidecode, beautifulsoup4, gevent, google-api-python-client, google-cloud-firestore, google-cloud-scheduler, google-cloud-secret-manager, google-cloud-storage, gunicorn, markupsafe, odfpy, openpyxl, pandas, protobuf, requests, scipy, tqdm, uk-covid19, xlrd
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/appengine.py, src/england_data/constants.py, src/england_data/copy_to_gcs.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/covid-19-open-data/blob/main/README.md
- README SHA: 3972db1911fac00958dc5e2c80439b6ca5263b88
- Manifests: src/Dockerfile, src/requirements.txt
- Sampled source files: src/__init__.py, src/appengine.py, src/england_data/constants.py, src/england_data/copy_to_gcs.sh
- Git tree state: captured
- Evidence fingerprint: 260e1bbfcf9165df514ca7f67412c45c4ae3d82b3433e304dabd8bb907611b42

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
