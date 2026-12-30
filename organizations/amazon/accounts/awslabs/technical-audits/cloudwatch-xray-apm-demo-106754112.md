# awslabs/cloudwatch-xray-apm-demo

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cloudwatch-xray-apm-demo
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:12:31+00:00

## Project purpose

This app was used during the demo for the ARC315 session on re:Invent at 11/29/2017.

## Why this project is used

Demo on how to use Amazon CloudWatch custom metrics with either Collectd or CloudWatch logs, so you don't introduce latency on your apps. This demo also uses the AWS X-Ray daemon to send tracing information to X-Ray.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Bundler manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/my_app.rb, lib/my_services/factorial.rb, lib/my_services/fibonacci.rb, lib/udp/udp_client.rb

## Setup and usage

- 2) Installation: Launch the stack from the template at cloudformation/cloudwatch-xray-apm-demo-cfn.yaml.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cloudwatch-xray-apm-demo/blob/master/README.md
- README SHA: ba2af2d223bad83e9a63200a6ebb577820670b52
- Manifests: Gemfile
- Sampled source files: lib/my_app.rb, lib/my_services/factorial.rb, lib/my_services/fibonacci.rb, lib/udp/udp_client.rb
- Git tree state: captured
- Evidence fingerprint: 2786a4aeeaae3cdbd144562cc3f3892171bacc89837a4a63ef3b9f5bbf3b8aee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
