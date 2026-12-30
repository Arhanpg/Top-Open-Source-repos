# GoogleCloudPlatform/dataproc-pubsub-spark-streaming

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataproc-pubsub-spark-streaming
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:54:43+00:00

## Project purpose

In this tutorial you learn how to deploy an Apache Spark streaming application on Cloud Dataproc and process messages from Cloud Pub/Sub in near real-time. The system you build in this scenario generates thousands of random tweets, identifies trending hashtags over a sliding window, saves results in Cloud Datastore, and displays the results on a web page.

## Why this project is used

In this tutorial you learn how to deploy an Apache Spark streaming application on Cloud Dataproc and process messages from Cloud Pub/Sub in near real-time. The system you build in this scenario generates thousands of random tweets, identifies trending hashtags over a sliding window, saves results in Cloud Datastore, and displays the results on a web page.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Scala, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/datastore, Faker, google-cloud-datastore, google-cloud-pubsub, maven-shade-plugin, ratelimit, scala-maven-plugin, scalacheck_2.11, scalatest-maven-plugin, scalatest_2.11, spark-streaming-pubsub-demo, spark-streaming-pubsub_2.11, spark-streaming_2.11
- Build/package tools: npm-compatible manifest, Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: http_function/index.js, spark/src/main/scala/demo/DataStoreConverter.scala, spark/src/main/scala/demo/HashTagsStreaming.scala, spark/src/main/scala/demo/TrendingHashtags.scala

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataproc-pubsub-spark-streaming/blob/master/README.md
- README SHA: 92c13d54465c7843a61e9694a7fb3c70f0384b6f
- Manifests: http_function/package.json, spark/pom.xml, tweet-generator/requirements.txt
- Sampled source files: http_function/index.js, spark/src/main/scala/demo/DataStoreConverter.scala, spark/src/main/scala/demo/HashTagsStreaming.scala, spark/src/main/scala/demo/TrendingHashtags.scala
- Git tree state: captured
- Evidence fingerprint: 2fe3da3a164d0a1a9fbd81e2daa200a5d0273095c22f15a6b2fb535928dbdf3f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
