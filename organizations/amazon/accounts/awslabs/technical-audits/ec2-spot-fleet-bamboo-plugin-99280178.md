# awslabs/ec2-spot-fleet-bamboo-plugin

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ec2-spot-fleet-bamboo-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:44:00+00:00

## Project purpose

While using Spot Fleet, it is possible that you will be outbid and your instances will be terminated. Any builds running on terminated instances will not be completed.

## Why this project is used

Plugin for Atlassian Bamboo, a continuous integration (CI) tool. The plugin allows users to associate an EC2 Spot Fleet with Bamboo to complete tasks as a part of the CI process.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Fluent, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: AwsSpotFleetBambooPlugin, atlassian-bamboo-api, atlassian-bamboo-web, atlassian-fisheye-api, atlassian-plugins-osgi, atlassian-plugins-osgi-testrunner, atlassian-spring-scanner-annotation, atlassian-spring-scanner-external-jar, atlassian-spring-scanner-maven-plugin, atlassian-spring-scanner-parent, atlassian-spring-scanner-runtime, bitbucket-api, clover-maven-plugin, commons-httpclient, commons-lang, confluence, gson, guava, javax.inject, jira-core, jsr311-api, junit, maven-bamboo-plugin, maven-compiler-plugin, mockito-all, org.eclipse.gemini.blueprint.core, powermock-api-mockito, powermock-module-junit4, powermock-module-junit4-common, powermock-reflect, spring, spring-core, spring-osgi-core, stash-api
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/AwsSpotFleetBambooPlugin/SpotFleetConfigurator.java, src/main/java/AwsSpotFleetBambooPlugin/SpotFleetTaskExecution.java, src/main/java/AwsSpotFleetBambooPlugin/StringConstants.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Create a security group with the necessary ports opened: Your security group must exist in the same region that you plan on running Fleet
- Create a security group with the necessary ports opened: The plugin supports these regions:
- Create a security group with the necessary ports opened: * "us-east-1 (N. Virginia)"
- Create a security group with the necessary ports opened: * "us-west-1 (N. California)"
- Create a security group with the necessary ports opened: * "us-west-2 (Oregon)"
- Create a security group with the necessary ports opened: * "eu-west-1 (Ireland)
- Create a security group with the necessary ports opened: * "eu-central-1 (Frankfurt)"
- Create a security group with the necessary ports opened: * "ap-southeast-1 (Singapore)"

## Evidence and provenance

- README: https://github.com/awslabs/ec2-spot-fleet-bamboo-plugin/blob/master/README.md
- README SHA: 045c4c041bf04e2f44de9eadc16111f55631b643
- Manifests: pom.xml, target/classes/META-INF/maven/com.atlassian.plugin/atlassian-spring-scanner-annotation/pom.xml, target/classes/META-INF/maven/com.atlassian.plugin/atlassian-spring-scanner-runtime/pom.xml
- Sampled source files: src/main/java/AwsSpotFleetBambooPlugin/SpotFleetConfigurator.java, src/main/java/AwsSpotFleetBambooPlugin/SpotFleetTaskExecution.java, src/main/java/AwsSpotFleetBambooPlugin/StringConstants.java
- Git tree state: captured
- Evidence fingerprint: 0ca91c1ce10d0bd6a48a7a146761b5f0ccfe3f3fb9ba2876e0298e342bcc840e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
