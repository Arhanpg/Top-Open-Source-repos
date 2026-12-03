# amazon-archives/aws-iot-mqtt-load-generator

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-iot-mqtt-load-generator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:26:12+00:00

## Project purpose

Configurable load generator for MQTT messages

## Why this project is used

Configurable load generator for MQTT messages

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML, JavaScript, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-iot-mqtt-load-generator, aws-java-sdk-s3, bcprov-jdk16, exp4j, guava, javaee-endorsed-api, javaee-web-api, maven-compiler-plugin, maven-dependency-plugin, maven-war-plugin, org.eclipse.paho.client.mqttv3, webservices-rt
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/webapp/js/app.js, src/main/java/com/amazonaws/service/iot/mqttloadapp/ApplicationConfig.java, src/main/java/com/amazonaws/service/iot/mqttloadapp/model/ExpressionFunction.java, src/main/java/com/amazonaws/service/iot/mqttloadapp/model/Function.java

## Setup and usage

- Installation: There is a AWS CloudFormation template available that will spin up an AWS ElasticBeanstalk environment, in the default VPC of the account. The Beanstalk environment will be a single-instance configuration to keep the cost to a minimum. The template will have the following parameters:
- Installation: * location of the built version of the application
- Installation: * config_root - Specify the s3 folder location under which the mqtt.properties configuration file can be found
- Installation: * template_root - using default value, leave blank
- Installation: * loadconfig_root - using default value, leave blank
- Installation: Output parameters will be the URL at which the environment is accessible

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-iot-mqtt-load-generator/blob/master/README.md
- README SHA: 8c932cdfebab707989072de19956ba8a06d147de
- Manifests: pom.xml
- Sampled source files: src/main/webapp/js/app.js, src/main/java/com/amazonaws/service/iot/mqttloadapp/ApplicationConfig.java, src/main/java/com/amazonaws/service/iot/mqttloadapp/model/ExpressionFunction.java, src/main/java/com/amazonaws/service/iot/mqttloadapp/model/Function.java
- Git tree state: captured
- Evidence fingerprint: 6f3f49866ad4d1398212df8ee8e24ad03e0b1aa9f4bb31736b4a1fbd8e2d5413

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
