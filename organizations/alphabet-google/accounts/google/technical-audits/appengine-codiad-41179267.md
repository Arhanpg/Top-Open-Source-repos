# google/appengine-codiad

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/appengine-codiad
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:11:19+00:00

## Project purpose

This repo defines a Docker Image that can be used to run Codiad on App Engine Managed VMs.

## Why this project is used

Codiad(Cloud IDE) on Google App Engine

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Makefile, HTML, PHP
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ide-proxy/server.js, codiad/git-credential-gerrit.sh, codiad/start.sh, dev-common/gcloud_docker_auth.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: As can be seen in the above diagram, the authentication for each user is done by MVM. Users are
- Security: authenticated with their cloud credential for the cloud project. The IDE is accessed by all users
- Security: using the same secure URL, e.g. https://codiad-YOUR_CLOUD_PROJECT.appspot.com.
- Security: The Codiad containers are run by project's service account and not by user's credential. No user's
- Security: credential is stored anywhere in the container by the system.
- Security: Codiad containers for all users are run in the same machine and there is no security boundary
- Security: established for them. Hence a user A's container could potentially access user B's container.

## Evidence and provenance

- README: https://github.com/google/appengine-codiad/blob/master/README.md
- README SHA: a10652b3a80c0ca3aba099faa4d1722caeaa1f71
- Manifests: codiad/Dockerfile, codiad/Makefile, dev-common/Dockerfile, dev-common/Makefile, dind/Dockerfile, dind/Makefile
- Sampled source files: ide-proxy/server.js, codiad/git-credential-gerrit.sh, codiad/start.sh, dev-common/gcloud_docker_auth.sh
- Git tree state: captured
- Evidence fingerprint: b19aae551272ee05ed0c602c90d8156dc116585c7553bf105e93085c44c814c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
