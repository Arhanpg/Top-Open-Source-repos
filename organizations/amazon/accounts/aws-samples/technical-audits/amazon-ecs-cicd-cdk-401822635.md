# aws-samples/amazon-ecs-cicd-cdk

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecs-cicd-cdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T00:01:36+00:00

## Project purpose

This project provides sample code on how to deploy a containerized Java microservice with a Blue/Green Deployment Strategy using AWS CodePipeline and to create the underlying Amazon ECS infrastructure using AWS Cloud Development Kit (CDK) in Java.

## Why this project is used

This project provides sample code on how to deploy a containerized Java microservice with a Blue/Green Deployment Strategy using AWS CodePipeline and to create the underlying Amazon ECS infrastructure using AWS Cloud Development Kit (CDK) in Java.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: codepipeline-actions, core, ec2, ecr, ecs, ecs-cicd-cdk, ecs-patterns, exec-maven-plugin, lambda, maven-compiler-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/aws/pattern/cicd/CicdBlueGreenStack.java, src/main/java/com/aws/pattern/EcsCicdCdkApp.java, src/main/java/com/aws/pattern/infrastructure/EcsInfrastructureStack.java, src/main/resources/cdk_custom_resources/create_deployment_group.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecs-cicd-cdk/blob/main/README.md
- README SHA: 3b6c2ebf78c8399a33648df231ae19ad7f4da679
- Manifests: pom.xml
- Sampled source files: src/main/java/com/aws/pattern/cicd/CicdBlueGreenStack.java, src/main/java/com/aws/pattern/EcsCicdCdkApp.java, src/main/java/com/aws/pattern/infrastructure/EcsInfrastructureStack.java, src/main/resources/cdk_custom_resources/create_deployment_group.py
- Git tree state: captured
- Evidence fingerprint: 608d635f0670e4e06ce3f89c7c85a04395b3d3d9e3dec1f02212d3ff0dfdb523

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
