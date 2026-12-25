# awslabs/aws-greengrass-labs-parsec-provider

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-parsec-provider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:41:37+00:00

## Project purpose

Welcome to the Parsec Provider plug-in for AWS IoT Greengrass v2. This community component allows AWS IoT Greengrass devices to integrate hardware security solutions using the open-source Parsec project from [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io). Starting from the Greengrass v2.8 release, Parsec can be used as an alternative to the [PKCS#11 Provider](https://docs.aws.amazon.com/greengrass/v2/developerguide/pkcs11-provider-component.html) to manage the creation and storage of private keys within hardware-enforced security boundaries on a variety of platforms, including devices that use a Hardware Security Module (HSM) or a Trusted Platform Module (TPM). With ongoing investment from the open-source community, Parsec is making it easier and more portable to integrate cloud-native applications with an increasing number of diverse hardware security solutions.

## Why this project is used

Welcome to the Parsec Provider plug-in for AWS IoT Greengrass v2. This community component allows AWS IoT Greengrass devices to integrate hardware security solutions using the open-source Parsec project from [Cloud Native Computing Foundation (CNCF)](https://www.cncf.io). Starting from the Greengrass v2.8 release, Parsec can be used as an alternative to the [PKCS#11 Provider](https://docs.aws.amazon.com/greengrass/v2/developerguide/pkcs11-provider-component.html) to manage the creation and storage of private keys within hardware-enforced security boundaries on a variety of platforms, including devices that use a Hardware Security Module (HSM) or a Trusted Platform Module (TPM). With ongoing investment from the open-source community, Parsec is making it easier and more portable to integrate cloud-native applications with an increasing number of diverse hardware security solutions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-iot-device-sdk, flatten-maven-plugin, greengrass, hamcrest-core, junit-jupiter-api, logback-classic, lombok, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, nucleus, parsec-greengrass-plugin, parsec-java, parsec-jca-java, parsec-testcontainers
- Build/package tools: Docker build configuration, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecCryptoKeyService.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecCryptoKeysSpi.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecKeyOperationHandler.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecURI.java

## Setup and usage

- Installation and Usage: The AWS IoT Greengrass Core software includes an installer that sets up your device as a Greengrass
- Installation and Usage: core device. To successfully provision your device and register it with the AWS IoT service, you
- Installation and Usage: need a private key and a corresponding certificate in order to establish trust and a secure
- Installation and Usage: connection between your device and the service. There are also various additional resources that
- Installation and Usage: need to exist within the cloud to represent and manage your device once it is connected. The process
- Installation and Usage: of creating all of these assets is collectively known as *provisioning*.
- Installation and Usage: AWS IoT Greengrass v2 supports a variety of provisioning methods, summarised as follows:
- Installation and Usage: - **Automatic** provisioning. The private key, device certificate, and all other resources are

## Limitations and caveats

- Limitations: Currently, the Parsec Provider plug-in for AWS IoT Greenrass v2 is only supported on Linux devices.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-parsec-provider/blob/main/README.md
- README SHA: 097981ef2b4d16bb1a7b87fa9f1ce0104cb8a276
- Manifests: pom.xml, parsec-greengrass-plugin/pom.xml, parsec-greengrass-run-config/docker/Dockerfile
- Sampled source files: parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecCryptoKeyService.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecCryptoKeysSpi.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecKeyOperationHandler.java, parsec-greengrass-plugin/src/main/java/com/aws/greengrass/security/provider/parsec/ParsecURI.java
- Git tree state: captured
- Evidence fingerprint: 23dd04a6fbd6ff3a4d045588309c1a0b3e86c07189c6fac3b1ee6d5dbe106cc3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
