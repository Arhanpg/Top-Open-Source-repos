# industrial-edge/interconnectivity-solution-with-iih

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/interconnectivity-solution-with-iih
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:14:57+00:00

## Project purpose

This document provides an overview of the data integration process utilizing various connectors and protocols within the industrial automation environment. The integration involves extracting data from a Programmable Logic Controller (PLC) using the S7+ Connector via the Industrial Information Hub (IIH), transferring selected data to a SQL database bidirectionally through the Axtesys SQL Connector, exchanging other data bidirectionally with a Manufacturing Execution System (MES) via OPC UA Server, and transmitting data to Insights Hub (IH) via MQTT protocol.

## Why this project is used

This document provides an overview of the data integration process utilizing various connectors and protocols within the industrial automation environment.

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

- Usage: OPC UA Client: After the successful setup of all previous steps, an endpoint should be available that can be used to access the data from the S7+ Connector.
- Usage: OPC UA Client: Use a OPC UA Client of your choice and establish a connection to the IIH endpoint.
- Usage: OPC UA Client: Use the variable **Set_Machine_Velocity** to increase/decrease the velocity of the machine simulation. Try setting up a velocity of **1000**, so the machine exceeds the critical temperature level and shuts down automatically. This produces well presentable data.

## Limitations and caveats

- Limitations and Good2Knows: - Transfer can only be enabled from S7+ to MSSQL
- Limitations and Good2Knows: - Old values are temporarily stored, so that partial reads from S7+ are still written as a whole row in the MSSQL table
- Limitations and Good2Knows: - Data might be not reliable. If necessary, this feature can be removed.
- Limitations and Good2Knows: - Dashboard was tested with 20 active variables. More variables might exceed the display limits and need further UI adjustments.
- Limitations and Good2Knows: - The connectivity suite can be reused for other use-cases but need adjustements for the data retrieval from the databus and also for the data transmission, as the protocols vary.

## Evidence and provenance

- README: https://github.com/industrial-edge/interconnectivity-solution-with-iih/blob/main/README.md
- README SHA: a77b97a9ecb65da26a053bbcd20d3b2cddd26bc7
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 278910ae96c944107e447623603b69e4808f1a49e79c5958a23b3f6f56c9a21e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
