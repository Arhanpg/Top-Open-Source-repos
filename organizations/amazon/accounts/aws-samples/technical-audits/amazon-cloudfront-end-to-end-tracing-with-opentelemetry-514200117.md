# aws-samples/amazon-cloudfront-end-to-end-tracing-with-opentelemetry

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-end-to-end-tracing-with-opentelemetry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:03:14+00:00

## Project purpose

This is the associated repository for the AWS blog on how to setup an end-to-end tracing with OpenTelemetry that starts from Amazon CloudFront. An end-to-end tracing, or E2E tracing is a great tool to have in order to identify problems in a modern, distributed architecture. Although a tracing starts from Amazon CloudFront technically does not qualify as a true end-to-end tracing since it does not consider the things happen in the client, you can expand the concepts covered in the blog post and setup your own E2E tracing starting from your clients.

## Why this project is used

This is the associated repository for the AWS blog on how to setup an end-to-end tracing with OpenTelemetry that starts from Amazon CloudFront. An end-to-end tracing, or E2E tracing is a great tool to have in order to identify problems in a modern, distributed architecture. Although a tracing starts from Amazon CloudFront technically does not qualify as a true end-to-end tracing since it does not consider the things happen in the client, you can expand the concepts covered in the blog post and setup your own E2E tracing starting from your clients.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, JavaScript, Smarty, Java, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: prepare-application-docker-images/demo-app/src/main/java/com/example/demo/DemoApplication.java, prepare-application-docker-images/demo-app/src/main/java/com/example/demo/MainController.java, provisioning-infrastructure/cf-tracing-processor.js, provisioning-infrastructure/cf-tracing-request.js

## Setup and usage

- Installation: In this section, we explain steps to install the presented architecture in your AWS account.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-end-to-end-tracing-with-opentelemetry/blob/main/README.md
- README SHA: 76dc0462365f7d6ed82c737078a8b3e5debf4848
- Manifests: prepare-application-docker-images/Makefile, prepare-application-docker-images/demo-app/build.gradle, prepare-application-docker-images/demo-app/Dockerfile
- Sampled source files: prepare-application-docker-images/demo-app/src/main/java/com/example/demo/DemoApplication.java, prepare-application-docker-images/demo-app/src/main/java/com/example/demo/MainController.java, provisioning-infrastructure/cf-tracing-processor.js, provisioning-infrastructure/cf-tracing-request.js
- Git tree state: captured
- Evidence fingerprint: 70ecdf1aebc126f9385d50d373e9baad7fea2aef7f08bbbce2875ec1e2ada83a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
