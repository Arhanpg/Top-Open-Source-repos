# GoogleCloudPlatform/cloud-pubsub-mqtt-proxy

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-pubsub-mqtt-proxy
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:19:07+00:00

## Project purpose

This repository is archived, and no further development is expected. If you need a solution to integrate a MQTT broker with Cloud Pub/Sub, refer to https://github.com/GoogleCloudPlatform/mqtt-cloud-pubsub-connector

## Why this project is used

A proxy between Cloud Pub/Sub and MQTT

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java
- Frameworks/libraries: Unknown / not established
- Dependency names: checkstyle, google-api-services-pubsub, guava, junit, maven-assembly-plugin, maven-checkstyle-plugin, maven-compiler-plugin, moquette-broker, mqtt-cloud-pubsub-proxy, org.eclipse.paho.client.mqttv3
- Build/package tools: Maven project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudPubsub.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudPullMessageTask.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudRenewMessageTask.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/RetryHttpInitializerWrapper.java

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Issues: 1. Wildcard subscriptions are not supported in this version.
- Known Issues: 2. Clients may receive certain messages that were published before they subscribed.
- Known Issues: 3. The proxy server only supports QoS 1. Each message will be delivered at least once.
- Known Issues: It is possible to receive duplicate messages.
- Known Issues: 4. Advanced MQTT features, namely retainable messages and last will messages,
- Known Issues: are not supported for the multiple server setup.
- Known Issues: [2]:https://github.com/andsel/moquette
- Known Issues: [3]:https://eclipse.org/paho/clients/java/

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-pubsub-mqtt-proxy/blob/master/README.md
- README SHA: 882352f3f5f7629e48a37eb5eb8d1ec4994fa59e
- Manifests: mqtt_cloud_pubsub_proxy/pom.xml
- Sampled source files: mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudPubsub.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudPullMessageTask.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/GcloudRenewMessageTask.java, mqtt_cloud_pubsub_proxy/src/main/java/com/google/cloud/pubsub/proxy/gcloud/RetryHttpInitializerWrapper.java
- Git tree state: captured
- Evidence fingerprint: 0095c883d33efb8a837cf3f2b5d83f16e83f753c6b85c981ac7918567cd6ef8d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
