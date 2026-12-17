# amazon-archives/timely-security-analytics

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/timely-security-analytics
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:19:22+00:00

## Project purpose

This repo contains demo code for the Timely Security Analytics and Analysis presentation at the Amazon Web Services 2015 Re:Invent conference. We are open sourcing this project so that others may learn from it and potentially build on it. It really contains three interesting, independent units:

## Why this project is used

Demo code for the Timely Security Analytics and Analysis 2015 Re:Invent presentation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Scala, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-java-sdk, cloudtrailanalysisdemo, geoip2, junit, maven-assembly-plugin, maven-scala-plugin, maven-surefire-plugin, mockito-all, scala-library, scalatest-maven-plugin, scalatest_2.10, spark-core_2.10, spark-hive_2.10, spark-sql_2.10, spark-streaming_2.10
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/resources/sparkShell.sh, src/main/resources/startStreaming.sh, src/main/scala/CloudTrailToSQL.scala, src/main/scala/reinvent/securityanalytics/CloudTrailProfileAnalyzer.scala

## Setup and usage

No setup information established.

## Limitations and caveats

- timely-security-analytics Overview: This repo contains demo code for the Timely Security Analytics and Analysis presentation at the Amazon Web Services 2015 Re:Invent conference. We are open sourcing this project so that others may learn from it and potentially build on it. It really contains three interesting, independent units:
- timely-security-analytics Overview: * CloudTrailToSQL - See the comments at the top of the file which contain instructions to convert your AWS CloudTrail logs to a Spark Data Frame which you can then query with SQL
- timely-security-analytics Overview: * reinvent.securityanalytics.CloudTrailProfileAnalyzer is a Spark Streaming application which will read your CloudTrail logs (new and historical), build profiles based on those logs, and alert you when activity deviates from those profiles.
- timely-security-analytics Overview: * S3LogsToSQL is alpha code to convert your Amazon S3 logs into tables which can be queried.
- timely-security-analytics Overview: This page will be updated with a link to the video of the talk, when it is available.
- timely-security-analytics Overview: Do you want to run SQL queries over your CloudTrail logs? Well, you're in the right place. This code is written so you can cut-and-paste it into a spark-shell and then start running SQL queries (hence why there is no package in this code and I've used as few libraries as possible). All the libraries it requires are already included in the build of 
- timely-security-analytics Overview: 1. Provision an EMR cluster with Spark 1.4.1 and an IAM role that has CloudTrail and S3 describe and read permissions.
- timely-security-analytics Overview: 2. SSH to that cluster and run that spark-shell, e.g. spark-shell --master yarn-client --num-executors 40 --conf spark.executor.cores=2

## Evidence and provenance

- README: https://github.com/amazon-archives/timely-security-analytics/blob/master/README.md
- README SHA: 5176f1fded9586afd8f47e1941f58557625b7851
- Manifests: pom.xml
- Sampled source files: src/main/resources/sparkShell.sh, src/main/resources/startStreaming.sh, src/main/scala/CloudTrailToSQL.scala, src/main/scala/reinvent/securityanalytics/CloudTrailProfileAnalyzer.scala
- Git tree state: captured
- Evidence fingerprint: 535076d8fa9e65b346198db9f61cca4ce48438576278a8d9518b7ef3487fbeec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
