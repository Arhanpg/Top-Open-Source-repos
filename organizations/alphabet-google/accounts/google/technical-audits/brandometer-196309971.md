# google/brandometer

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/brandometer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:08:03+00:00

## Project purpose

N.B. This is not an officially supported Google product

## Why this project is used

N.B. This is not an officially supported Google product

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-BasicAuth, Flask-Bootstrap, Flask-WTF, Jinja2, MarkupSafe, google-cloud-bigquery, google-cloud-bigquery-storage, google-cloud-firestore, ipython, itsdangerous, mock-firestore, pandas, protobuf, pyarrow, pytest, werkzeug
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: creative/app/main.py, receiver/main.py, creative/app/forms.py, creative/app/survey_collection.py

## Setup and usage

- Quick start to deployment: 1. Create a Google Cloud project with billing enabled.
- Quick start to deployment: Take note of the project id.
- Quick start to deployment: 2. Download source code from github on your workstation.
- Quick start to deployment: git clone https://github.com/google/brandometer.git
- Quick start to deployment: 3. Set up project with gcloud
- Quick start to deployment: Run command: gcloud auth login. It will pop up a new login page to authorize your account
- Quick start to deployment: 4. After login, set up the project config to your working PROJECT_ID
- Quick start to deployment: gcloud config set project $YOUR_PROJECT_ID

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/brandometer/blob/master/README.md
- README SHA: 4cdea4672d8a97cd33f78186e262d17319847bea
- Manifests: receiver/requirements.txt, creative/app/requirements.txt
- Sampled source files: creative/app/main.py, receiver/main.py, creative/app/forms.py, creative/app/survey_collection.py
- Git tree state: captured
- Evidence fingerprint: 7179d47a32e8ff69fa150b359aa8cce3fd8630e03095bc9c918ff6ef6f4a0ee9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
