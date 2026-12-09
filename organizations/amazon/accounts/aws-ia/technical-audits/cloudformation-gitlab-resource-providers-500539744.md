# aws-ia/cloudformation-gitlab-resource-providers

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/cloudformation-gitlab-resource-providers
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:10:25+00:00

## Project purpose

This collection of [AWS CloudFormation resource types][1] allow GitLab to be controlled using [AWS CloudFormation][2].

## Why this project is used

GitLab CFN Registry resource

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell, Dockerfile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: assertj-core, aws-cloudformation-rpdk-java-plugin, build-helper-maven-plugin, common-gitlab-cloudformation-utils, commons-lang3, exec-maven-plugin, gitlab-code-tag, gitlab-groups-group, gitlab-groups-groupaccesstogroup, gitlab-groups-usermemberofgroup, gitlab4j-api, jacoco-maven-plugin, junit-jupiter, log4j-api, log4j-core, log4j-slf4j-impl, lombok, maven-compiler-plugin, maven-jar-plugin, maven-resources-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, mockito-junit-jupiter, parent-gitlab-cloudformation
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/api/models/AccessToken.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/AbstractCombinedResourceHandler.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/AbstractGitlabCombinedResourceHandler.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/GitLabUtils.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/cloudformation-gitlab-resource-providers/blob/main/README.md
- README SHA: 736d0c20bc4154b232e8874af7bd6055abab1331
- Manifests: pom.xml, common-gitlab-cloudformation-utils/pom.xml, GitLab-Code-Tag/pom.xml, GitLab-Groups-Group/pom.xml, GitLab-Groups-GroupAccessToGroup/pom.xml, GitLab-Groups-UserMemberOfGroup/pom.xml
- Sampled source files: common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/api/models/AccessToken.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/AbstractCombinedResourceHandler.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/AbstractGitlabCombinedResourceHandler.java, common-gitlab-cloudformation-utils/src/main/java/com/gitlab/aws/cfn/resources/shared/GitLabUtils.java
- Git tree state: captured
- Evidence fingerprint: 5fec934c42e192bde4694979ad928177fbf8c100e071a9e147fcb02fbee1c677

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
