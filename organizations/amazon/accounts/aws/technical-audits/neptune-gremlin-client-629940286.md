# aws/neptune-gremlin-client

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/neptune-gremlin-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:22:11+00:00

## Project purpose

A Java Gremlin client for Amazon Neptune that allows you to change the endpoints used by the client as it is running. Includes an endpoint refresh agent that can get cluster topology details, and update the client on a periodic basis. You can supply your own custom endpoint selectors to configure the client for a subset of instances in your cluster based on tags, instance types, instance IDs, Availability Zones, etc.

## Why this project is used

A Java Gremlin client for Amazon Neptune that allows you to change the endpoints used by the client as it is running.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: airline, amazon-neptune-sigv4-signer, aws-core, aws-lambda-java-core, central-publishing-maven-plugin, git-commit-id-maven-plugin, gremlin-client, gremlin-client-demo, gremlin-driver, jackson-databind, junit-jupiter, lambda, maven-assembly-plugin, maven-clean-plugin, maven-compiler-plugin, maven-dependency-plugin, maven-deploy-plugin, maven-gpg-plugin, maven-install-plugin, maven-jar-plugin, maven-javadoc-plugin, maven-resources-plugin, maven-shade-plugin, maven-site-plugin, maven-source-plugin, maven-surefire-plugin, mockito-core, neptune, neptune-endpoints-info-lambda, neptune-gremlin-client, neptunedata, retry4j, sdk-core, slf4j-simple, utils
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gremlin-client-demo/src/main/java/software/amazon/lambda/NeptuneGremlinClientExampleLambda.java, gremlin-client-demo/src/main/java/software/amazon/neptune/ApplicationRunner.java, gremlin-client-demo/src/main/java/software/amazon/neptune/ContinuousReadDemo.java, gremlin-client-demo/src/main/java/software/amazon/neptune/CustomSelectorsDemo.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Apache TinkerPop compatibility: The major version of the Neptune Gremlin Client tracks the Apache TinkerPop gremlin-driver minor version it is built against:
- Apache TinkerPop compatibility: | Neptune Gremlin Client | Apache TinkerPop gremlin-driver |
- Apache TinkerPop compatibility: These lines are maintained on separate branches: 4.x-dev (4.x / TinkerPop 3.7.x) and main (5.x / TinkerPop 3.8.x). Choose the client major version whose TinkerPop line matches your application's gremlin-driver version.
- Limitations: The solution presented here uses a fixed set of target groups, one per database instance endpoint. If your database cluster topology changes, you may need to remove some of those target groups and add others. If you don't keep the target groups up-to-date with the cluster topology, topology changes that trigger a refresh of the connection pools and
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/neptune-gremlin-client/blob/main/README.md
- README SHA: 7a24f3adeed3badc3be42c1ac1078d20bf55d39e
- Manifests: pom.xml, gremlin-client-demo/pom.xml, gremlin-client/pom.xml, neptune-endpoints-info-lambda/pom.xml
- Sampled source files: gremlin-client-demo/src/main/java/software/amazon/lambda/NeptuneGremlinClientExampleLambda.java, gremlin-client-demo/src/main/java/software/amazon/neptune/ApplicationRunner.java, gremlin-client-demo/src/main/java/software/amazon/neptune/ContinuousReadDemo.java, gremlin-client-demo/src/main/java/software/amazon/neptune/CustomSelectorsDemo.java
- Git tree state: captured
- Evidence fingerprint: fbc8bb9ca55f410d8408a62861bd7ba21c2fe37e7c15a53778e0acc3205fd45b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
