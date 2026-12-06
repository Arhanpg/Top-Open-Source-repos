# GoogleCloudPlatform/apigee-anthos-service-mesh-demo

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/apigee-anthos-service-mesh-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:03:53+00:00

## Project purpose

This demo extends the existing GCP Boutique Shop Microservices demo to show how to use Apigee for exposing internal gRPC services (inside the mesh) as RESTful APIs to external consumers (outside the mesh).

## Why this project is used

This demo extends the existing GCP Boutique Shop Microservices demo to show how to use Apigee for exposing internal gRPC services (inside the mesh) as RESTful API to external consumers (outside the mesh).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, JavaScript, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/trace-agent, @grpc/grpc-js, @grpc/proto-loader, google-protobuf, pkg
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: orderservice/src/index.js, api-ingress/cleanup.sh, api-ingress/deploy.sh, apigee/proxies/Orders-v1/apiproxy/resources/jsc/grpc_error.js

## Setup and usage

- (QuickStart) Demo CloudShell setup tutorial: Use the following GCP CloudShell tutorial, and follow the instructions.
- (QuickStart) Demo CloudShell setup tutorial: [](https://ssh.cloud.google.com/cloudshell/open?cloudshell_git_repo=https://github.com/GoogleCloudPlatform/apigee-anthos-service-mesh-demo&cloudshell_git_branch=main&cloudshell_workspace=.&cloudshell_tutorial=docs/cloudshell-tutorial.md)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/apigee-anthos-service-mesh-demo/blob/main/README.md
- README SHA: fed26bf32665b98d7571a4e70d721e37670b83ef
- Manifests: orderservice/package.json
- Sampled source files: orderservice/src/index.js, api-ingress/cleanup.sh, api-ingress/deploy.sh, apigee/proxies/Orders-v1/apiproxy/resources/jsc/grpc_error.js
- Git tree state: captured
- Evidence fingerprint: f16ffd2f81eda5db63f4aefcf8f2380dafe34a9a291efead45fd60c9678e42d8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
