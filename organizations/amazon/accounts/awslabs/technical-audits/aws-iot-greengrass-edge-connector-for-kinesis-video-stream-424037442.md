# awslabs/aws-iot-greengrass-edge-connector-for-kinesis-video-stream

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iot-greengrass-edge-connector-for-kinesis-video-stream
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:07:24+00:00

## Project purpose

AWS IoT Greengrass Edge Connector for Kinesis Video Streams is a reference design of a Greengrass v2 Component for ingesting video from the edge to AWS Kinesis Video Streams. The Component connects to IP Cameras within the same network, reads the feed via RTSP and uploads the video fragments to AWS Kinesis Video Streams. This component supports features like Edge Video Caching, Scheduled Video Recording, Scheduled Video Uploading, Live Streaming and Historical Video Uploading via MQTT.

## Why this project is used

AWS IoT Greengrass Edge Connector for Kinesis Video Streams is a reference design of a Greengrass v2 Component for ingesting video from the edge to AWS Kinesis Video Streams. The Component connects to IP Cameras within the same network, reads the feed via RTSP and uploads the video fragments to AWS Kinesis Video Streams. This component supports features like Edge Video Caching, Scheduled Video Recording, Scheduled Video Uploading, Live Streaming and Historical Video Uploading via MQTT.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Java, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Gradle build file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main/java/com/aws/iot/edgeconnectorforkvs/controller/HistoricalVideoController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/controller/LiveVideoStreamingController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/controller/RecordingController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/dataaccessor/KvsClient.java

## Setup and usage

- Getting Started: Please follow the Getting Started guide to bootstrap resources like SiteWise Models, Assets and Secrets in your AWS account which are used by the Edge Connector for KVS Component. Then follow the below steps to deploy the EdgeConnectorForKVS component on your Greengrass core device
- Getting Started: 1. Sign in to the AWS Greengrass Console. In the navigation menu, choose **Components**.
- Getting Started: 2. On the **Components** page, on the **Public components** tab, select aws.iot.EdgeConnectorForKVS .
- Getting Started: 3. On the **aws.iot.EdgeConnectorForKVS** page, choose **Deploy**.
- Getting Started: 4. On the **Add to deployment** popup, select an existing deployment group that was created when you installed the Greeengrass core software (Nucleus), then choose **Next**.
- Getting Started: 5. On the **Specify target**, you do not need to update any options, simply choose **Next**.
- Getting Started: 6. On the **Select components** page, verify that the **aws.iot.EdgeConnectorForKVS** component is selected, and choose **Next**.
- Getting Started: 7. On the **Configure components** page, select the **aws.iot.EdgeConnectorForKVS**, and choose **Configure component** from the top right of the menu. This will open the **Configuration update** page.

## Limitations and caveats

- Platform: This component requires that the Greengrass device be running a Linux operating system. It supports all architectures supported by Greengrass.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iot-greengrass-edge-connector-for-kinesis-video-stream/blob/main/README.md
- README SHA: aa5b3b501c86566eee7785701cc37332b5a906e6
- Manifests: build.gradle
- Sampled source files: src/main/java/com/aws/iot/edgeconnectorforkvs/controller/HistoricalVideoController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/controller/LiveVideoStreamingController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/controller/RecordingController.java, src/main/java/com/aws/iot/edgeconnectorforkvs/dataaccessor/KvsClient.java
- Git tree state: captured
- Evidence fingerprint: fbcde1df87694e57d7e2db200ad623682c8d514ec318c346eae1cc7635e30f4b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
