# aws/aws-sdk-java-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-java-v2
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:26:43+00:00

## Project purpose

The **AWS SDK for Java 2.0** is a rewrite of 1.0 with some great new features. As with version 1.0, it enables you to easily work with [Amazon Web Services][aws] but also includes features like non-blocking IO and pluggable HTTP implementation to further customize your applications. You can get started in minutes using ***Maven*** or any build system that supports MavenCentral as an artifact source.

## Why this project is used

The official AWS SDK for Java - Version 2

## Core features

- Provides a way to plug in your own HTTP implementation.: Provides a way to plug in your own HTTP implementation.
  - Evidence: README.md#New Features for 2.0
- Provides first class support for non-blocking IO in Async clients.: Provides first class support for non-blocking IO in Async clients.
  - Evidence: README.md#New Features for 2.0

## Technology stack

- Languages: Java, Python, Gherkin, Shell, HTML, CSS, Scilab, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: ${project.artifactId}, DynamoDBLocal, accessanalyzer, acm, acmpca, amp, amplify, amplifybackend, annotations, apache-client, apache5-client, apigateway, apigatewaymanagementapi, apigatewayv2, appconfig, appflow, appintegrations, applicationautoscaling, applicationdiscovery, applicationinsights, appmesh, appstream, appsync, archetypes, archunit, archunit-junit5, arns, assertj-core, athena, auditmanager, auth, auth-crt, autoscaling, autoscalingplans, aws-cbor-protocol, aws-core, aws-crt-client, aws-json-protocol, aws-query-protocol, aws-sdk-java, aws-sdk-java-pom, aws-xml-protocol, backup, batch, bom, bom-internal, braket, budgets, build-helper-maven-plugin, build-tools, byte-buddy, central-publishing-maven-plugin, checkstyle, checksums, checksums-spi, chime, cloud9, clouddirectory, cloudformation, cloudfront, cloudhsm, cloudhsmv2, cloudsearch, cloudsearchdomain, cloudtrail, cloudwatch, cloudwatch-metric-publisher, cloudwatchevents, cloudwatchlogs, codeartifact, codebuild, codecommit, codedeploy, codegen, codegen-lite, codegen-lite-maven-plugin, codegen-maven-plugin, codeguruprofiler, codegurureviewer, codepipeline, codestarconnections, codestarnotifications, cognitoidentity, cognitoidentityprovider, cognitosync, commons-cli, commons-codec, commons-io, commons-lang, commons-lang3, comprehend, comprehendmedical, computeoptimizer, config, connect, connectcontactlens, connectparticipant, costandusagereport, costexplorer, customerprofiles, databasemigration, databrew, dataexchange, datapipeline, datasync, dax, detective, devicefarm, devopsguru, directconnect, directory, dlm, docdb, dynamodb, dynamodb-enhanced, ebs, ec2, ec2instanceconnect, ecr, ecrpublic
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/App.java, archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/DependencyFactory.java, archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/Handler.java, archetypes/archetype-lambda/src/main/resources/archetype-resources/src/main/java/__handlerClassName__.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-java-v2/blob/master/README.md
- README SHA: 7c8d78fe86530c3df9ce0e088eb33cae6d1bebff
- Manifests: pom.xml, archetypes/pom.xml, aws-sdk-java/pom.xml, bom-internal/pom.xml, bom/pom.xml, build-tools/pom.xml
- Sampled source files: archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/App.java, archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/DependencyFactory.java, archetypes/archetype-app-quickstart/src/main/resources/archetype-resources/src/main/java/Handler.java, archetypes/archetype-lambda/src/main/resources/archetype-resources/src/main/java/__handlerClassName__.java
- Git tree state: captured
- Evidence fingerprint: d01d9675cf8dd612976ab003cdd291a1c1ced4d6ef6f50dac1fe362744c6395e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
