# awslabs/amazon-redshift-json-schema-induction

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-redshift-json-schema-induction
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:04:10+00:00

## Project purpose

This library provide an API and Cli utility to perform schema induction on JSON data. In addition , it can generate DDL for Redshift external tables to allow user to perform PartiQL queries over the data in the table. Last , the library can generate a json tree to represent the learned schema of the data and annotate it with types from the formal schema of the data (if one exists)

## Why this project is used

A tool to learn JSON schema from collection of documents and generate Create table statement for Redshift

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk, aws.json-schema-induction, commons-io, commons-lang3, gson, jackson-databind, json-schema-validator, junit-jupiter, maven-compiler-plugin, maven-deploy-plugin, maven-shade-plugin, maven-surefire-plugin, picocli, picocli-codegen, play-json_2.13, schema-induction, slf4j-api, slf4j-log4j12
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: schema-induction/src/main/java/aws/json/schema/induction/Cli.java, schema-induction/src/main/java/aws/json/schema/induction/JsonPathsReader.java, schema-induction/src/main/java/aws/json/schema/induction/JsonSchemaGenerator.java, schema-induction/src/main/java/aws/json/schema/induction/JsonStructureBuilder.java

## Setup and usage

- CLI Usage: java -jar aws-json-schema-induction.jar
- CLI Usage: [-ah] [-c= ] [-d= ] -i=
- CLI Usage: [-l= ] [-r= ] [-root= ]
- CLI Usage: -a, --array is the document a json array
- CLI Usage: -c, --cred= which type of s3 credentials to use (ec2|profile)
- CLI Usage: -d, --ddl= An output ddl file for Redshift
- CLI Usage: -h, --help display a help message
- CLI Usage: -i, --input= An input json file path.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-redshift-json-schema-induction/blob/master/README.md
- README SHA: d619d05874e163bec1fdf401364dab0cedbf9ca4
- Manifests: pom.xml, schema-induction/pom.xml
- Sampled source files: schema-induction/src/main/java/aws/json/schema/induction/Cli.java, schema-induction/src/main/java/aws/json/schema/induction/JsonPathsReader.java, schema-induction/src/main/java/aws/json/schema/induction/JsonSchemaGenerator.java, schema-induction/src/main/java/aws/json/schema/induction/JsonStructureBuilder.java
- Git tree state: captured
- Evidence fingerprint: f61bf6a33d7257544e590f53d6703b4c7cb8af44b71f842074ee9c02bb8b63e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
