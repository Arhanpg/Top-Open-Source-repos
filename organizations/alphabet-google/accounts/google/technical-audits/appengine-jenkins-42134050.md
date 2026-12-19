# google/appengine-jenkins

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/appengine-jenkins
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:15:17+00:00

## Project purpose

This package provides a Docker image running Jenkins behind NGINX. It is designed to be deployed to Google Managed VMs using the provided app.yaml configuration file, but could also be deployed to any other platform that supports Docker images.

## Why this project is used

This package provides a Docker image running Jenkins behind NGINX. It is designed to be deployed to Google Managed VMs using the provided app.yaml configuration file, but could also be deployed to any other platform that supports Docker images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Nginx
- Frameworks/libraries: Unknown / not established
- Dependency names: analysis-core, ant, branch-api, build-pipeline-plugin, checkstyle, cloudbees-folder, cobertura, conditional-buildstep, credentials, dashboard-view, findbugs, git, git-client, google-analytics-usage-reporter, google-cloud-backup, google-cloud-health-check, google-git-notes-publisher, google-jenkins-war, google-metadata-plugin, google-oauth-plugin, google-source-plugin, google-storage-plugin, htmlpublisher, javadoc, jenkins-war, jquery, ldap, mailer, mapdb-api, matrix-auth, matrix-project, maven-dependency-plugin, maven-plugin, maven-war-plugin, mercurial, multiple-scms, oauth-credentials, parameterized-trigger, promoted-builds, rebuild, reverse-proxy-auth-plugin, run-condition, scm-api, ssh-credentials, subversion, throttle-concurrents, token-macro, workflow-step-api, yaml-project
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bundle/build-bundle.sh, image/base/devshell/authorized_keys.sh, image/base/devshell/startup.sh, image/base/gcloud_docker_auth.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/appengine-jenkins/blob/master/README.md
- README SHA: e97a165d069e3306e15f562e021e720a63b4bf7a
- Manifests: bundle/pom.xml
- Sampled source files: bundle/build-bundle.sh, image/base/devshell/authorized_keys.sh, image/base/devshell/startup.sh, image/base/gcloud_docker_auth.sh
- Git tree state: captured
- Evidence fingerprint: e2410fe062cbc6d2d261df3dae2f5afe20439b8ead8a0cd5f7f7774f2b2e6bcf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
