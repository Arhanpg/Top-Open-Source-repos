# GoogleCloudPlatform/appengine-blobstoremigrator-python

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/appengine-blobstoremigrator-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:06:15+00:00

## Project purpose

This tool is a drop-in module that allows you to migrate all of your Blobstore blobs into a Google Cloud Storage (GCS) bucket. In doing so, the tool will store a Datastore mapping from the existing blob key to the GCS filename. Additionally, it is possible to create a blob key for the new GCS file that can be used with other existing Google App Engine APIs (e.g., Image API); this new blob key is also stored in the Datastore mapping.

## Why this project is used

This tool is a drop-in module that allows you to migrate all of your Blobstore blobs into a Google Cloud Storage (GCS) bucket. In doing so, the tool will store a Datastore mapping from the existing blob key to the GCS filename. Additionally, it is possible to create a blob key for the new GCS file that can be used with other existing Google App Engine APIs (e.g., Image API); this new blob key is also stored in the Datastore mapping.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: GoogleAppEngineCloudStorageClient, GoogleAppEngineMapReduce, GoogleAppEnginePipeline
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/app/__init__.py, src/app/config.py, src/app/migrator.py

## Setup and usage

- Getting started: This tool will upload to App Engine as a new module named blob-migrator.
- Getting started: Unless you happen to already have a module of that name, you can simply
- Getting started: upload the code without impacting your existing application. (If you do
- Getting started: happen to have a module of that name, you can change this tool by editing
- Getting started: src/app.yaml; search for "module: blob-migrator".)
- Getting started: First build the source (i.e., download the required libraries) using
- Getting started: the following command:
- Getting started: This will populate the src/lib folder with the required libraries.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/appengine-blobstoremigrator-python/blob/master/README.md
- README SHA: e260c17327fc0658588a512ba1627b03ae88837a
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/app/__init__.py, src/app/config.py, src/app/migrator.py
- Git tree state: captured
- Evidence fingerprint: e1efe8b535a046b461eaad573beec720046230aeff304e8e73c40b76d89bc9f3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
