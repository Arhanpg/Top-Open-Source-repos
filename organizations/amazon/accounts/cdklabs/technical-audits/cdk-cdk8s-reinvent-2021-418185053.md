# cdklabs/cdk-cdk8s-reinvent-2021

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-cdk8s-reinvent-2021
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:23:05+00:00

## Project purpose

Demo application used to demonstrate the AWS CDK and CDK8s working side by side.

## Why this project is used

Demo application used to demonstrate the AWS CDK and CDK8s working side by side.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Makefile, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, cdk-cdk8s-reinvent-2021, cdk8s, cdk8s-plus-21, constructs, core, ec2, ecr-assets, eks, exec-maven-plugin, junit-jupiter-api, junit-jupiter-engine, maven-clean-plugin, maven-compiler-plugin, maven-jar-plugin, spring-boot-devtools, spring-boot-maven-plugin, spring-boot-starter-test, spring-boot-starter-thymeleaf, spring-boot-starter-web
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/myorg/springbootapp/Main.java, src/main/java/com/myorg/springbootdeploy/aws/Main.java, src/main/java/com/myorg/springbootdeploy/k8s/Main.java, src/main/java/com/myorg/springbootapp/GreetController.java

## Setup and usage

- Usage: All operations in this application are invoked via the Makefile, which contains some useful targets.
- Usage: - make deploy: Compile and deploy the application.
- Usage: - make destroy: Destroy the application.
- Usage: - make stack: Synthesize the CloudFormation stack into cdk.out directory.
- Usage: - make manifest: Synthesize the Kubernetes manifest into dist directory.
- Usage: - make install: Install application dependencies.
- Usage: - make run: Run the application locally.
- Usage: - make container: Run the application locally inside a container.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-cdk8s-reinvent-2021/blob/main/README.md
- README SHA: e077d9fb0673f93fd1e50a983dee0a028e2e7a7f
- Manifests: Makefile, pom.xml, image/Dockerfile
- Sampled source files: src/main/java/com/myorg/springbootapp/Main.java, src/main/java/com/myorg/springbootdeploy/aws/Main.java, src/main/java/com/myorg/springbootdeploy/k8s/Main.java, src/main/java/com/myorg/springbootapp/GreetController.java
- Git tree state: captured
- Evidence fingerprint: 42bbc4aa993b6ee441653aca5ff9f5e6ad8d59870cf964471849f513083856c6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
