# amazon-archives/microservices-greeting

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/microservices-greeting
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:23:07+00:00

## Project purpose

= Greeting Microservice

## Why this project is used

Microservices Deploy Options on AWS - 1/3 microservice

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: ${project.artifactId}, aws-lambda-java-core, aws-serverless-java-container-jersey, aws-xray-recorder-sdk-core, bom-all, docker-maven-plugin, greeting, jackson-annotations, jackson-core, jackson-databind, javax.inject, jaxrs, jersey-hk2, jersey-media-json-jackson, maven-assembly-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-war-plugin, slf4j-api, slf4j-jdk14, unirest-java, wildfly-swarm-plugin
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/org/aws/samples/compute/greeting/GreetingEndpoint.java, src/main/java/org/aws/samples/compute/greeting/GreetingHandler.java, src/main/java/org/aws/samples/compute/greeting/MyApplication.java, src/main/java/org/aws/samples/compute/greeting/StartupBean.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/microservices-greeting/blob/master/readme.adoc
- README SHA: 0612062c4f01a10ea5ef00b6ed1afee059464531
- Manifests: Dockerfile, pom.xml
- Sampled source files: src/main/java/org/aws/samples/compute/greeting/GreetingEndpoint.java, src/main/java/org/aws/samples/compute/greeting/GreetingHandler.java, src/main/java/org/aws/samples/compute/greeting/MyApplication.java, src/main/java/org/aws/samples/compute/greeting/StartupBean.java
- Git tree state: captured
- Evidence fingerprint: 78616ad82a8df74acc3351fbaa9bdc8a435a2871bccf2f59a8bf4fb32ee0e192

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
