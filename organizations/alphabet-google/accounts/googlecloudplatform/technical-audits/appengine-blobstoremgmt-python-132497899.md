# GoogleCloudPlatform/appengine-blobstoremgmt-python

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/appengine-blobstoremgmt-python
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T01:00:35+00:00

## Project purpose

This is not an officially supported Google product and will not be continually maintained. This tool is an App Engine app run by a customer, and therefore has no SLA.

## Why this project is used

This tool provides a graphic user interface that can be used to manage blobs stored in the Google App Engine Blobstore API

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/templates/index.js, src/app/._models.py, src/app/__init__.py

## Setup and usage

- Getting Started: These instructions will deploy a new App Engine service to your project,
- Getting Started: called blob-management.
- Getting Started: To deploy, run the following commands:
- Getting Started: $ gcloud config set project [your-project-id]
- Getting Started: $ gcloud app deploy src/app.yaml
- Getting Started: When the deployment is complete, you can access the tool at the following
- Getting Started: https://blob-management-dot-[your-project-id].appspot.com
- Getting Started: **Note:** While this app is written in Python, because it is a stand-alone service,

## Limitations and caveats

- Application security: The endpoints of the service are configured as login: admin, so only certain
- Application security: users in your project will be able to access them. By default, all project
- Application security: Owners, Editors, and Viewers, as well as users with the App Engine Admin role
- Application security: **Note:** because of the above, this means that project Viewers will be able to
- Application security: create, update, and delete blobs rather than simply being able to view them. If this
- Application security: is not desired behavior, you can modify the blob-management service to implement
- Application security: additional fine-grained authorization.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/appengine-blobstoremgmt-python/blob/master/README.md
- README SHA: c958c9e25ad46b18727dd746d80af49387d89c20
- Manifests: none
- Sampled source files: src/main.py, src/templates/index.js, src/app/._models.py, src/app/__init__.py
- Git tree state: captured
- Evidence fingerprint: 522adfcccf8550cb2c5da64d6a7f6fbf1d2636ea8bb945f6a900d1873a4b5d41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
