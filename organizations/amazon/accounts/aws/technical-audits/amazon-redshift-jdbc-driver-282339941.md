# aws/amazon-redshift-jdbc-driver

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-redshift-jdbc-driver
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T14:57:54+00:00

## Project purpose

The Amazon JDBC Driver for Redshift is a Type 4 JDBC driver that provides database connectivity through the standard JDBC application program interfaces (APIs) available in the Java Platform, Enterprise Editions. The Driver provides access to Redshift from any Java application, application server, or Java-enabled applet.

## Why this project is used

Redshift JDBC Driver. It supports JDBC 4.2 specification.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-client, auth, bcprov-jdk18on, bctls-jdk18on, bcutil-jdk18on, bndlib, bom, build-helper-maven-plugin, checkstyle, classloader-leak-test-framework, client, commons-codec, gettext-maven-plugin, hamcrest-core, hamcrest-library, httpclient, jackson-annotations, jackson-core, jackson-databind, jackson-dataformat-cbor, jacoco-maven-plugin, jcp, jsoup, junit-jupiter-api, junit-jupiter-engine, junit-jupiter-params, karaf-maven-plugin, maven-antrun-plugin, maven-assembly-plugin, maven-bundle-plugin, maven-checkstyle-plugin, maven-clean-plugin, maven-compiler-plugin, maven-deploy-plugin, maven-enforcer-plugin, maven-gpg-plugin, maven-install-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-project-info-reports-plugin, maven-release-plugin, maven-resources-plugin, maven-scm-provider-gitexe, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, maven-toolchains-plugin, mockito-core, mockito-inline, org.osgi.core, org.osgi.enterprise, properties-maven-plugin, redshift, redshift-jdbc42, redshiftserverless, sdk-core, ssooidc, sts, templating-maven-plugin
- Build/package tools: Gradle build file, Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java-templates/com/amazon/redshift/util/BuildInfo.java, src/main/java/com/amazon/redshift/AuthMech.java, src/main/java/com/amazon/redshift/core/BaseConnection.java, src/main/java/com/amazon/redshift/core/BaseQueryKey.java

## Setup and usage

- Installation and Configuration of Driver: See Amazon Redshift JDBC Driver Installation and Configuration Guide for more information.
- Installation and Configuration of Driver: Here are download links for the latest release:
- Installation and Configuration of Driver: * https://s3.amazonaws.com/redshift-downloads/drivers/jdbc/2.3.0/redshift-jdbc42-2.3.0.jar
- Installation and Configuration of Driver: * https://s3.amazonaws.com/redshift-downloads/drivers/jdbc/2.3.0/redshift-jdbc42-2.3.0.zip
- Installation and Configuration of Driver: It also available on Maven Central, groupId: com.amazon.redshift and artifactId: redshift-jdbc42.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-redshift-jdbc-driver/blob/master/README.md
- README SHA: 7bd19e90a3b779d15f5fba1e51e08ab1e457e29f
- Manifests: build.gradle, pom.xml
- Sampled source files: src/main/java-templates/com/amazon/redshift/util/BuildInfo.java, src/main/java/com/amazon/redshift/AuthMech.java, src/main/java/com/amazon/redshift/core/BaseConnection.java, src/main/java/com/amazon/redshift/core/BaseQueryKey.java
- Git tree state: captured
- Evidence fingerprint: e3b25d9bfb1be5990f1a90eaee11ac172087c14390350cd64bfc06b694cfe01a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
