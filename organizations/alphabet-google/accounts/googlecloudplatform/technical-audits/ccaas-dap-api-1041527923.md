# GoogleCloudPlatform/ccaas-dap-api

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/ccaas-dap-api
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:36:09+00:00

## Project purpose

The **Google CCaaS** (formerly known as CCAI Platform) provides the **Direct Access Point (DAP) API**, which enterprises implement and host. This **API Response Direct Access Point (API DAP)** allows for the evaluation of multiple conditions, both within and outside your CRM or enterprise back-office infrastructure, to intelligently route sessions. When an end-user calls in, their contact data is compared against the API data. Based on these comparisons, the contact is then routed to a specific point within the Interactive Voice Response (IVR) system.

## Why this project is used

The **Google CCaaS** (formerly known as CCAI Platform) provides the **Direct Access Point (DAP) API**, which enterprises implement and host. This **API Response Direct Access Point (API DAP)** allows for the evaluation of multiple conditions, both within and outside your CRM or enterprise back-office infrastructure, to intelligently route sessions. When an end-user calls in, their contact data is compared against the API data. Based on these comparisons, the contact is then routed to a specific point within the Interactive Voice Response (IVR) system.

## Core features

- **Serverless & Scalable**: Runs as a Google Cloud Function that scales automatically with load. One warm instance is kept by default so callers never wait on a : **Serverless & Scalable**: Runs as a Google Cloud Function that scales automatically with load. One warm instance is kept by default so callers never wait on a cold start, and each instance handles up to 80 concurrent requests.
  - Evidence: README.md#Key Features
- **Automated CI/CD Pipeline**: Integrates with Google Cloud Build for a complete Continuous Integration/Continuous Deployment pipeline. Every git push to the mai: **Automated CI/CD Pipeline**: Integrates with Google Cloud Build for a complete Continuous Integration/Continuous Deployment pipeline. Every git push to the main branch automatically lints, tests, scans, and deploys the function.
  - Evidence: README.md#Key Features
- **Secure by Design**:: **Secure by Design**:
  - Evidence: README.md#Key Features
- Uses a **secret API key** for authenticating requests from the Google CCaaS, compared in constant time.: Uses a **secret API key** for authenticating requests from the Google CCaaS, compared in constant time.
  - Evidence: README.md#Key Features
- API keys are securely managed using **Google Secret Manager**, with support for zero-downtime key rotation.: API keys are securely managed using **Google Secret Manager**, with support for zero-downtime key rotation.
  - Evidence: README.md#Key Features
- **Fails closed**: if no API key is configured, every request is rejected.: **Fails closed**: if no API key is configured, every request is rejected.
  - Evidence: README.md#Key Features
- API keys are never logged, and phone numbers and email addresses are masked in debug logs.: API keys are never logged, and phone numbers and email addresses are masked in debug logs.
  - Evidence: README.md#Key Features
- Structured JSON logs with severity levels for Cloud Logging and alerting.: Structured JSON logs with severity levels for Cloud Logging and alerting.
  - Evidence: README.md#Key Features
- The deployment pipeline is governed by a dedicated, least-privilege **IAM Service Account**.: The deployment pipeline is governed by a dedicated, least-privilege **IAM Service Account**.
  - Evidence: README.md#Key Features
- **Developer-Friendly**: Includes scripts for local development, testing, and code linting to ensure code quality and consistency.: **Developer-Friendly**: Includes scripts for local development, testing, and code linting to ensure code quality and consistency.
  - Evidence: README.md#Key Features
- **Continuous Integration**: A GitHub Actions workflow lints, tests, and audits dependencies on Node.js 24 and 26 for every push and pull request, and Dependabot: **Continuous Integration**: A GitHub Actions workflow lints, tests, and audits dependencies on Node.js 24 and 26 for every push and pull request, and Dependabot opens weekly update PRs.
  - Evidence: README.md#Key Features
- **Portable & Future-Proof**: The build configuration is decoupled from the source repository, making it easy to use with any Git provider (e.g., Google Source, : **Portable & Future-Proof**: The build configuration is decoupled from the source repository, making it easy to use with any Git provider (e.g., Google Source, GitHub, GitLab, Bitbucket) without changing the build logic.
  - Evidence: README.md#Key Features
- **Twinning**: Allows agents to forward calls to their mobile phones.: **Twinning**: Allows agents to forward calls to their mobile phones.
  - Evidence: README.md#Other Routing Features
- **Percent Allocation Groups**: Distribute call/chat percentages among agent groups.: **Percent Allocation Groups**: Distribute call/chat percentages among agent groups.
  - Evidence: README.md#Other Routing Features
- **Queue Priority**: Prioritize specific queues for faster routing.: **Queue Priority**: Prioritize specific queues for faster routing.
  - Evidence: README.md#Other Routing Features

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @eslint/js, @google-cloud/functions-framework, eslint, globals, supertest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/ccaas-dap-api/blob/main/README.md
- README SHA: 82792e078f70d4847b358eada84e3549a809eadf
- Manifests: package.json
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 43d1b3c1137d2d23869dde5c9024d37881858b264782deedadde56864f812819

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
