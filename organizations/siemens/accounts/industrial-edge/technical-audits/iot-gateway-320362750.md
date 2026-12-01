# industrial-edge/iot-gateway

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/iot-gateway
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:52:37+00:00

## Project purpose

Using the Industrial Edge system apps to preprocess PLC data and push it to the cloud

## Why this project is used

Using the IE system apps to preprocess PLC data and push it to the cloud

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Installation: Please refer to the Installation documentation.
- Usage: To publish preprocessed data of the PLC to the cloud, the Flow Creator is used to receive the data published to the Databus by the OPC UA Connector, preprocess it and publish the result to the topic the Cloud Connector is listening to.
- Usage: With the following flow, the filling level of the tank is used to calculate the flowrate of the tanks filling which is then published to the AWS IoT thing.
- Usage: Configure the Industrial Edge System Applications according to the Installation documentation and deploy the provided flow into the Flow creator.
- Usage: Before deploying the flow enter the user credentials configured in Databus in the MQTT-Node.
- Usage: Start the flow and the PLC Program. The calculated flowrate is now visible in the aws IoT management console:
- Usage: ![aws result flowrate](./docs/graphics/iot-gateway-aws-console-flowrate.png

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/iot-gateway/blob/main/README.md
- README SHA: d86b9d28e428b8d5916ae9740190cbfd9a853ba4
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: dcbe2929f7986a3d0556dc5aa37c351cff486c82cca70b9e753e72cec5c5c84e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
