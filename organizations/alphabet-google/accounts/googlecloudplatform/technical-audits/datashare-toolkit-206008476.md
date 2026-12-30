# GoogleCloudPlatform/datashare-toolkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/datashare-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:00:37+00:00

## Project purpose

_This is not an officially supported Google product._

## Why this project is used

DIY commercial datasets on Google Cloud Platform

## Core features

- Publisher UI for creating data sharing policies, managing user accounts, creating views: Publisher UI for creating data sharing policies, managing user accounts, creating views
  - Evidence: README.md#Key Features
- Ingestion performed by a Google Cloud Function: Ingestion performed by a Google Cloud Function
  - Evidence: README.md#Key Features
- GCP Marketplace integration for selling your data: GCP Marketplace integration for selling your data
  - Evidence: README.md#Key Features
- Multicast client: Multicast client
  - Evidence: README.md#Key Features

## Technology stack

- Languages: JavaScript, Vue, Python, HCL, Shell, Jinja, Go, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/bigquery, @google-cloud/functions-framework, @google-cloud/pubsub, @google-cloud/resource-manager, @google-cloud/service-usage, @google-cloud/storage, @hapi/joi, @mdi/font, @mdi/js, @vue/cli-plugin-babel, @vue/cli-plugin-eslint, @vue/cli-service, @vue/eslint-config-prettier, async-retry, axios, babel-eslint, cds-shared, chai, chai-as-promised, cloud.google.com/go/pubsub, compression, cookie-parser, core-js, cors, eslint, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-vue, express, firebase, firebase-admin, gcp-metadata, github.com/mitchellh/go-homedir, github.com/sirupsen/logrus, github.com/spf13/cobra, github.com/spf13/viper, googleapis, jsonschema, jsonwebtoken, jwks-rsa, minimist, mocha, moment, ms, node-cache, node-sass, nodemon, nyc, prettier, sass, sass-loader, strip-json-comments, style-loader, stylus, stylus-loader, supertest, swagger-jsdoc, swagger-ui-express, underscore, uuid, uuid4, vee-validate, vue, vue-cli-plugin-vuetify, vue-form, vue-material-design-icons, vue-notification, vue-router, vue-session, vue-template-compiler, vuetify, vuetify-loader, vuex, yaml
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: api/v1/src/accounts/index.js, api/v1/src/admin/index.js, api/v1/src/datasets/index.js, api/v1/src/policies/index.js

## Setup and usage

- Getting started with Datashare: If you plan to use GCP Marketplace integration, the production project that you install and manage Datashare from must follow the required naming convention (punctuation and spaces not allowed): [yourcompanyname]-public.
- Getting started with Datashare: Then get started, see the User Guide for usage information.

## Limitations and caveats

- _DIY commercial datasets on Google Cloud Platform_: _This is not an officially supported Google product._
- _DIY commercial datasets on Google Cloud Platform_: The Datashare Toolkit is a solution for data publishers to easily manage datasets residing within BigQuery. The toolkit includes functionality to ingest and entitle data, relieving consumers from much of the toil involved in onboarding datasets from a variety of providers. Publishers upload data files to a storage bucket and allocate permissioned d
- _DIY commercial datasets on Google Cloud Platform_: While these tools are used for data management and entitlement, they follow a bring-your-own-license (BYOL) for entitling publisher data. Hence, publishers should already have licensing arrangements for those consumers withing to access their data within GCP, and the consumers can furnish the GCP account ID's corresponding to their entitled user pr
- _DIY commercial datasets on Google Cloud Platform_: The toolkit is open-source. Some supporting infrastructure, such as storage buckets, serverless functions, and BigQuery datasets, must be maintained within GCP by publishers as a prerequisite. As a consumer, when the GCP accounts are added to the publisher entitlements, the published can be queried directly within BigQuery, ready to integrate into 

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/datashare-toolkit/blob/main/README.md
- README SHA: bafd494c837bc4142c93f78873466dd5cce645f7
- Manifests: client/Dockerfile, client/go.mod, frontend/Dockerfile, frontend/package.json, shared/package.json, api/v1/package.json
- Sampled source files: api/v1/src/accounts/index.js, api/v1/src/admin/index.js, api/v1/src/datasets/index.js, api/v1/src/policies/index.js
- Git tree state: captured
- Evidence fingerprint: 3b296a14b8a48ae0aea03dce4f08b0153a54be0ca62a689c51df1efe571f5848

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
