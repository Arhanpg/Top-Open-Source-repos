# awslabs/aws-greengrass-labs-database-influxdb

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-database-influxdb
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:24:43+00:00

## Project purpose

This AWS IoT Greengrass component allows you to provision and manage an InfluxDB database on your device.

## Why this project is used

The AWS IoT Greengrass Labs InfluxDB Component (aws.greengrass.labs.database.InfluxDB) allows you to provision and manage an InfluxDB database on your device.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/influxdb_utils.sh, src/influxDBTokenPublisher.py, src/influxDBTokenStreamHandler.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Container Security: * Greengrass does not manage or distribute the InfluxDB v2 Docker image referenced in this Greengrass component. You are responsible for securing Docker containers on your device and ensuring it does not contain vulnerabilities or security risks.
- Container Security: * HTTPS support is turned on by default; if you would like to use only HTTP, set ServerProtocol to http in the component configuration.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-database-influxdb/blob/main/README.md
- README SHA: 94c01bdd46ffe60493c3dbcc4d21be3e74acaf81
- Manifests: none
- Sampled source files: src/influxdb_utils.sh, src/influxDBTokenPublisher.py, src/influxDBTokenStreamHandler.py
- Git tree state: captured
- Evidence fingerprint: 084b6f48b58812ca8234bbb20d4777d137fbe4bbc850b9f44db1a07a11976b60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
