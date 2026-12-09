# awslabs/amazon-emr-user-role-mapper

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-emr-user-role-mapper
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:41:56+00:00

## Project purpose

This capability is intended to enable customers to use multi-tenant EMR clusters and provide their users from different organizations/departments to have segregated access to data in AWS. This application runs a proxy over the Instance Metadata Service available on EMR/EC2 hosts. The application determines the end user using the OS information for the connecting socket, and then invokes the mapping framework to map the user/group.

## Why this project is used

Application to securely map users on a multi tenant Amazon EMR cluster to different IAM Roles and then assume the mapped Role.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-emr-user-role-mapper, aws-glue-datacatalog-client-common, aws-java-sdk-core, aws-java-sdk-iam, aws-java-sdk-s3, aws-java-sdk-sts, emr-user-role-mapper-application, emr-user-role-mapper-provider, gson, guava, hadoop-common, hamcrest, hamcrest-core, hamcrest-library, hive-common, hive-exec, hive-metastore, hive-service, httpclient, jacoco-maven-plugin, javax.servlet-api, jersey-common, jersey-container-jetty-http, jersey-container-jetty-servlet, jersey-hk2, jersey-server, jersey-test-framework-core, jersey-test-framework-provider-grizzly2, jetty-server, jetty-servlet, jetty-util, junit, lombok, maven-assembly-plugin, maven-compiler-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, powermock-api-mockito2, powermock-module-junit4, s3storagebasedauthorizationmanager, slf4j-api, slf4j-log4j12, systems-platform, urm-credentials-provider
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/api/MetadataController.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/api/RequestFilter.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/ApplicationConfiguration.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/common/Constants.java

## Setup and usage

- Validating the Installation: If launching on EMR release 5.29 or later, or EC2 running Amazon Linux 2, run:
- Validating the Installation: [hadoop@ip-172-31-35-38 ~]$ sudo systemctl status emr-user-role-mapper
- Validating the Installation: ● emr-user-role-mapper.service - EMR process to map users to AWS IAM Roles.
- Validating the Installation: Loaded: loaded (/etc/systemd/system/emr-user-role-mapper.service; enabled; vendor preset: disabled)
- Validating the Installation: Active: active (running) since Thu 2020-12-17 19:09:50 UTC; 6min ago
- Validating the Installation: Process: 7284 ExecStart=/usr/bin/emr-user-role-mapper (code=exited, status=0/SUCCESS)
- Validating the Installation: Main PID: 7293 (java)
- Validating the Installation: If launching on EMR release 5.28 or earlier (EC2 using Amazon Linux 1 is not supported) run:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Limitations: URM does not work with tcp6 and IMDSv6 currently. Please do not use URM on installations that use tcp6 traffic along with IMDSv6.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-emr-user-role-mapper/blob/master/README.md
- README SHA: 4a1bf517362367045ec633f8a96ab51ac34be564
- Manifests: pom.xml, emr-user-role-mapper-application/pom.xml, emr-user-role-mapper-credentials-provider/pom.xml, emr-user-role-mapper-interface/pom.xml, emr-user-role-mapper-s3storagebasedauthorizationmanager/pom.xml
- Sampled source files: emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/api/MetadataController.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/api/RequestFilter.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/ApplicationConfiguration.java, emr-user-role-mapper-application/src/main/java/com/amazon/aws/emr/common/Constants.java
- Git tree state: captured
- Evidence fingerprint: 2f6b3717e63c182f775fa4a2da4da5732de55b5656a1205977e86c06668177a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
