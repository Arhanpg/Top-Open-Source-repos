# GoogleCloudPlatform/guacamole-on-gcp

- Company: Alphabet (Google)
- GitHub account: [https://github.com/GoogleCloudPlatform](https://github.com/GoogleCloudPlatform)
- Mapping status: official-project-linked
- Repository: [GoogleCloudPlatform/guacamole-on-gcp](https://github.com/GoogleCloudPlatform/guacamole-on-gcp)
- Default branch: main
- README: [Open upstream README](https://github.com/GoogleCloudPlatform/guacamole-on-gcp/blob/main/README.md)
- README blob SHA: 46d0a7141fba82c976644d41a803a623aa41cec9
- README bytes captured: 12670
- README truncated at capture limit: False
- Repository ID: 596937676
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploying Apache Guacamole on Google Cloud - provides terraform for deploying GCP resources as well as a Guacamole auth plugin to enable Identity Aware Proxy (IAP) integration.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T08:29:00+00:00

### Short excerpt (up to 300 words)

> Rather than exposing SSH Rather than exposing SSH 1. A **Google Cloud

### README headings

- Apache Guacamole on Google Cloud (GKE Autopilot + Identity-Aware Proxy)
- Architecture Overview
- How Authentication & Database Connectivity Work
- Repository Structure
- Prerequisites
- Quickstart Deployment Guide
- Step 1: Provision Google Cloud Infrastructure (Single-Stage Terraform)
- Step 2: Export Environment Variables from Terraform Outputs
- Step 3: Build the `guacamole-client-iap` Image & Deploy to GKE Autopilot
- Option A: Direct Deployment with `kubectl apply -k .`
- Option B: Managed Release with Google Cloud Deploy
- Step 4: Access the Guacamole Web UI
- Step 5 (Optional): Create Test VMs & Batch-Import Connections
- Teardown

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> Rather than exposing SSH

### Architecture and design: Architecture Overview

> Rather than exposing SSH

### Technology and requirements: Prerequisites

> 1. A **Google Cloud

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 68,098 |
| HCL | 41,606 |
| Shell | 15,035 |
| Go Template | 6,840 |
| Dockerfile | 2,028 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- client/Dockerfile (capture: captured)
- client/extensions/guacamole-auth-googleiap/pom.xml (capture: captured) — dependency clues: apache-rat-plugin, client-java, google-auth-library-bom, google-cloud-compute, guacamole-auth-googleiap, guacamole-ext, guice, javax.servlet-api, junit-jupiter, logback-classic, maven-compiler-plugin, maven-dependency-plugin, maven-jar-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, nimbus-jose-jwt

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 20
- Forks at capture: 8
- Last updated: 2026-11-27T12:19:43Z
- Last pushed: 2026-12-08T13:51:25Z
- Topics: google-cloud-platform, guacamole, identity-aware-proxy

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/GoogleCloudPlatform/guacamole-on-gcp)
- [README](https://github.com/GoogleCloudPlatform/guacamole-on-gcp/blob/main/README.md)
- [Issues](https://github.com/GoogleCloudPlatform/guacamole-on-gcp/issues)
- [Releases](https://github.com/GoogleCloudPlatform/guacamole-on-gcp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
