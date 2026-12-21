# GoogleCloudPlatform/bank-of-anthos

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bank-of-anthos
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:19:00+00:00

## Project purpose

)](https://cymbal-bank.fsi.cymbal.dev)

## Why this project is used

Retail banking sample application showcasing Kubernetes and Google Cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, HCL, HTML, Shell, CSS, Dockerfile, JavaScript, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: bank-of-anthos, cryptography, flask, google-auth, guava, gunicorn, jackson-databind, jacoco-maven-plugin, java-jwt, jib-maven-plugin, junit-jupiter-engine, ledgermonolith, lettuce-core, libraries-bom, log4j-api, log4j-core, maven-checkstyle-plugin, maven-compiler-plugin, maven-surefire-plugin, mockito-core, opentelemetry-exporter-gcp-trace, opentelemetry-instrumentation-flask, opentelemetry-instrumentation-jinja2, opentelemetry-instrumentation-requests, opentelemetry-propagator-gcp, opentelemetry-sdk, postgresql, pyjwt, requests, spring-boot-maven-plugin, spring-boot-starter, spring-boot-starter-actuator, spring-boot-starter-data-jpa, spring-boot-starter-log4j2, spring-boot-starter-logging, spring-boot-starter-parent, spring-boot-starter-web, spring-cloud-dependencies, spring-cloud-gcp-dependencies, spring-cloud-gcp-starter, spring-cloud-gcp-starter-trace, urllib3
- Build/package tools: Docker build configuration, Maven project manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/frontend/static/scripts/index.js, .github/workflows/ui-tests/cypress/support/index.js, src/accounts/accounts-db/initdb/1-load-testdata.sh, src/accounts/contacts/__init__.py

## Setup and usage

- Interactive quickstart (GKE): The following button opens up an interactive tutorial showing how to deploy Bank of Anthos in GKE:
- Interactive quickstart (GKE): [](https://ssh.cloud.google.com/cloudshell/editor?show=ide&cloudshell_git_repo=https://github.com/GoogleCloudPlatform/bank-of-anthos&cloudshell_workspace=.&cloudshell_tutorial=extras/cloudshell/tutorial.md)
- Quickstart (GKE): 1. Ensure you have the following requirements:
- Quickstart (GKE): - Google Cloud project.
- Quickstart (GKE): - Shell environment with gcloud, git, and kubectl.
- Quickstart (GKE): 2. Clone the repository.
- Quickstart (GKE): git clone https://github.com/GoogleCloudPlatform/bank-of-anthos
- Quickstart (GKE): 3. Set the Google Cloud project and region and ensure the Google Kubernetes Engine API is enabled.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bank-of-anthos/blob/main/README.md
- README SHA: f81893fd6a40d9d53e04f6d3d000adf82a9a433d
- Manifests: Makefile, pom.xml, src/frontend/Dockerfile, src/frontend/pyproject.toml, src/ledgermonolith/pom.xml, src/loadgenerator/Dockerfile
- Sampled source files: src/frontend/static/scripts/index.js, .github/workflows/ui-tests/cypress/support/index.js, src/accounts/accounts-db/initdb/1-load-testdata.sh, src/accounts/contacts/__init__.py
- Git tree state: captured
- Evidence fingerprint: ac4cc63677aa2302f595002985268e66233166b3fbbedd8336c2911b9679ade1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
