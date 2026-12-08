# aws-cloudformation/cloudformation-template-schema

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-template-schema
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:01:35+00:00

## Project purpose

The CloudFormation template schema is intended to improve the authoring experience for our customers. It is a simple code process which converts our existing Resource Specifications files into a JSON Schema formatted document. This schema can be integrated into many publicly available IDEs such as Visual Studio Code & PyCharm to provide inline syntax checking and code completion.

## Why this project is used

Inline syntax validation, documentation links and autocompletion for your CloudFormation templates.

## Core features

- Complete type-safe template authoring with IntelliSense-based completion: Complete type-safe template authoring with IntelliSense-based completion
  - Evidence: README.md#Key Features
- Support for both YAML and JSON templates: Support for both YAML and JSON templates
  - Evidence: README.md#Key Features
- Errors flagged for missing required properties: Errors flagged for missing required properties
  - Evidence: README.md#Key Features
- Integrated deep links to CloudFormation documentation for the resource or template section you are editing: Integrated deep links to CloudFormation documentation for the resource or template section you are editing
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: args4j, aws-cloudformation-template-schema, compiler, guava, jackson-core, jackson-databind, jackson-dataformat-yaml, junit, log4j-core, lombok, maven-assembly-plugin, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-install-plugin, maven-jar-plugin, maven-specifications-plugin, maven-surefire-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/aws/cfn/codegen/json/Main.java, src/main/java/aws/cfn/codegen/AttributeType.java, src/main/java/aws/cfn/codegen/CfnSpecification.java, src/main/java/aws/cfn/codegen/CfnSpecificationException.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-template-schema/blob/master/README.md
- README SHA: 15089d5fdb815eb708b4748e6ad96afd65a0631f
- Manifests: pom.xml
- Sampled source files: src/main/java/aws/cfn/codegen/json/Main.java, src/main/java/aws/cfn/codegen/AttributeType.java, src/main/java/aws/cfn/codegen/CfnSpecification.java, src/main/java/aws/cfn/codegen/CfnSpecificationException.java
- Git tree state: captured
- Evidence fingerprint: 62548268aaa5ae9f7d6505d59c0ba7ef9993c9125fef3160bd9dec5967e0b11b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
