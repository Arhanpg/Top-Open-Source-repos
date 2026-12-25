# aws/aws-toolkit-eclipse

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-toolkit-eclipse
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:42:29+00:00

## Project purpose

**On May 31, 2023 the AWS Toolkit for Eclipse reached end of life and is no longer supported by AWS.**

## Why this project is used

(End of life: May 31, 2023) AWS Toolkit for Eclipse

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, FreeMarker, HTML, Shell, CSS, XSLT
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk-bom, com.amazonaws.eclipse.${eclipse.target}, com.amazonaws.eclipse.bundles, com.amazonaws.eclipse.features, com.amazonaws.eclipse.javasdk, com.amazonaws.eclipse.releng, com.amazonaws.eclipse.root, com.amazonaws.eclipse.tests, com.amazonaws.eclipse.thirdparty, commons-io, jackson-dataformat-xml, jackson-dataformat-yaml, jackson-module-jaxb-annotations, javax.annotation-api, maven-bundle-plugin, maven-jar-plugin, target-platform-configuration, tycho-compiler-plugin, tycho-maven-plugin, tycho-packaging-plugin, tycho-surefire-plugin
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/CreateStackAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/EstimateTemplateCostAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/FormatTemplateAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/TemplateEditorBaseAction.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-toolkit-eclipse/blob/master/README.md
- README SHA: 34c6d9f8d6b5944e6516dfdf630c6d0050f1f4ab
- Manifests: pom.xml, bundles/pom.xml, features/pom.xml, releng/pom.xml, tests/pom.xml, thirdparty/pom.xml
- Sampled source files: bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/CreateStackAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/EstimateTemplateCostAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/FormatTemplateAction.java, bundles/com.amazonaws.eclipse.cloudformation/src/com/amazonaws/eclipse/cloudformation/actions/TemplateEditorBaseAction.java
- Git tree state: captured
- Evidence fingerprint: 79abadbfa6c263672b9d4569d7c3c8ae03822e68463ef40e8528eb3fadc3b448

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
