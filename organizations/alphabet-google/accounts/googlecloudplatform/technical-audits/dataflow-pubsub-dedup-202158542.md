# GoogleCloudPlatform/dataflow-pubsub-dedup

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/dataflow-pubsub-dedup
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:01:08+00:00

## Project purpose

This is the source code that accompanies the solution: Deduplication of messages with Cloud PubSub and Cloud Dataflow. This sample code demonstrates three approaches for deduplication:

## Why this project is used

This is the source code that accompanies the solution: Deduplication of messages with Cloud PubSub and Cloud Dataflow. This sample code demonstrates three approaches for deduplication:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Faker, beam-runners-apex, beam-runners-direct-java, beam-runners-flink_2.11, beam-runners-gearpump, beam-runners-google-cloud-dataflow-java, beam-runners-reference-java, beam-runners-samza, beam-runners-spark, beam-sdks-java-core, beam-sdks-java-io-google-cloud-platform, beam-sdks-java-io-hadoop-file-system, beam_df_dedup, cachetools, certifi, chardet, commons-codec, exec-maven-plugin, google-api-client, google-api-core, google-api-services-bigquery, google-api-services-pubsub, google-auth, google-cloud, google-cloud-bigquery, google-cloud-core, google-cloud-pubsub, google-http-client, google-resumable-media, googleapis-common-protos, grpc-google-iam-v1, grpc-netty, grpcio, guava, guava-jdk5, hadoop-common, hadoop-yarn-client, hamcrest-core, hamcrest-library, httpclient, idna, jackson-module-scala_2.11, joda-time, jul-to-slf4j, junit, maven-compiler-plugin, maven-jar-plugin, maven-shade-plugin, maven-surefire-plugin, mockito-core, nemo-compiler-frontend-beam, netty-handler, protobuf, pyasn1, pyasn1-modules, python-dateutil, pytz, requests, rsa, six, slf4j-api, slf4j-jdk14, slf4j-log4j12, spark-streaming_2.11, surefire-junit47, text-unidecode, urllib3
- Build/package tools: Maven project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bqschemas/bqviews.sh, bqschemas/createtables.sh, datagen/datagen.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Deduplication with Cloud PubSub and Cloud Dataflow on Google Cloud Platform: This is the source code that accompanies the solution: Deduplication of messages with Cloud PubSub and Cloud Dataflow. This sample code demonstrates three approaches for deduplication:
- Deduplication with Cloud PubSub and Cloud Dataflow on Google Cloud Platform: - PubSubIO: com.google.examples.dfdedup.DedupWithPubSubIO
- Deduplication with Cloud PubSub and Cloud Dataflow on Google Cloud Platform: - Distinct transform: com.google.examples.dfdedup.DedupWithDistinct
- Deduplication with Cloud PubSub and Cloud Dataflow on Google Cloud Platform: - Custom state based deduplication: com.google.examples.dfdedup.DedupWithStateAndGC

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/dataflow-pubsub-dedup/blob/master/README.md
- README SHA: 7eb8910a375e524c2559311cbb5387a15d6c14f1
- Manifests: beam_df_dedup/pom.xml, datagen/requirements.txt
- Sampled source files: bqschemas/bqviews.sh, bqschemas/createtables.sh, datagen/datagen.py
- Git tree state: captured
- Evidence fingerprint: 66b2a31877e635c80fa368652d64e2d9d1b9a742c4e84fb636b6ff10c2b3911a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
