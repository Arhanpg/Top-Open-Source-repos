# awslabs/ec2-spot-jenkins-plugin

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ec2-spot-jenkins-plugin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:45:04+00:00

## Project purpose

Use jenkinsci/ec2-fleet-plugin instead of awslabs/ec2-spot-jenkins-plugin

## Why this project is used

The EC2 Spot Jenkins plugin launches EC2 Spot instances as worker nodes for Jenkins CI server, automatically scaling the capacity with the load.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-credentials, aws-java-sdk, credentials, ec2-fleet, findbugs-maven-plugin, jackson2-api, objenesis, plugin, powermock-api-mockito2, powermock-module-junit4, ssh-slaves
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/amazon/jenkins/ec2fleet/CloudNanny.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2Api.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2FleetAutoResubmitComputerLauncher.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2FleetCloud.java

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/ec2-spot-jenkins-plugin/blob/master/README.md
- README SHA: 88ae681f760921b6ba8edd52fb028b0da2ae7a1b
- Manifests: pom.xml
- Sampled source files: src/main/java/com/amazon/jenkins/ec2fleet/CloudNanny.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2Api.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2FleetAutoResubmitComputerLauncher.java, src/main/java/com/amazon/jenkins/ec2fleet/EC2FleetCloud.java
- Git tree state: captured
- Evidence fingerprint: a691d694d8af3ac0470a6ee032a5d7cd384d654370fec04a858ad689aece9a0c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
