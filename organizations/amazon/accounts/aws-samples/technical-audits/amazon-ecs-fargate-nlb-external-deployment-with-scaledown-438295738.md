# aws-samples/amazon-ecs-fargate-nlb-external-deployment-with-scaledown

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecs-fargate-nlb-external-deployment-with-scaledown
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T09:48:52+00:00

## Project purpose

When you're using a Network Load Balancer (NLB) and have long-running connections, closing all tasks at once will cause a spike in new inbound connections. This has the potential to overload your service or cause unnecessary scale-up/increased latencies. This aws-samples show on how you can control the tasks running with AWS Fargate on an Amazon Elastic Container Service (ECS) cluster through an _external deployment_ controller, adding some capabilities that isn't currently possible through the CodeDeploy integration. It's aimed at being triggered from a CI/CD pipeline, and the coordination of the AWS Lambdas involved is done through an AWS Step Function, which allow the control over the whole process.

## Why this project is used

When you're using a Network Load Balancer (NLB) and have long-running connections, closing all tasks at once will cause a spike in new inbound connections. This has the potential to overload your service or cause unnecessary scale-up/increased latencies. This aws-samples show on how you can control the tasks running with AWS Fargate on an Amazon Elastic Container Service (ECS) cluster through an _external deployment_ controller, adding some capabilities that isn't currently possible through the CodeDeploy integration. It's aimed at being triggered from a CI/CD pipeline, and the coordination of the AWS Lambdas involved is done through an AWS Step Function, which allow the control over the whole process.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: step/external_deployment_check.js, step/external_deployment_scaledown.js, step/external_deployment_step.js, step/external_deployment_swap.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecs-fargate-nlb-external-deployment-with-scaledown/blob/main/README.md
- README SHA: d8dacd54a997bed68aaee7a05d7eaff869d44d4e
- Manifests: step/package.json
- Sampled source files: step/external_deployment_check.js, step/external_deployment_scaledown.js, step/external_deployment_step.js, step/external_deployment_swap.js
- Git tree state: captured
- Evidence fingerprint: b15c5853f948996f615bf2c94b06fbba0629f05bf43961d51bf053403235dd51

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
