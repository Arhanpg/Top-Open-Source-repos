# awslabs/aws-greengrass-labs-dashboard-grafana

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-dashboard-grafana
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:21:31+00:00

## Project purpose

This AWS IoT Greengrass component allows you to provision and manage a local Grafana instance on your device.

## Why this project is used

The AWS IoT Greengrass Labs Grafana Component (aws.greengrass.labs.dashboard.Grafana) allows you to provision and manage a local Grafana instance on your device.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/retrieveGrafanaSecrets.py, src/run_grafana.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Container Security: * Greengrass does not manage or distribute the Grafana Docker image referenced in this Greengrass component. You are responsible for securing Docker containers on your device and ensuring it does not contain vulnerabilities or security risks.
- Container Security: * HTTPS support is turned on by default; if you would like to use only HTTP, set ServerProtocol to http in the component configuration.
- Container Security: * Consider using Docker secrets with Grafana as directed in the Grafana documentation.
- Container Security: * The component will expect Grafana secrets to be present at
- Container Security: * {configuration:/GrafanaMountPath}/greengrass_grafana_secrets/admin_password and
- Container Security: * {configuration:/GrafanaMountPath}/greengrass_grafana_secrets/admin_username
- Container Security: * Additional secrets for datasources are expected at {artifacts:decompressedPath}/aws-greengrass-labs-dashboard-grafana/src/datasources.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-dashboard-grafana/blob/main/README.md
- README SHA: 670019271cf8e86206b1558a4ef7514ac34a5a82
- Manifests: none
- Sampled source files: src/retrieveGrafanaSecrets.py, src/run_grafana.sh
- Git tree state: captured
- Evidence fingerprint: 929ad34a16054047ccc816e3a19c17da16ca6415ada90a55aa2ce09c0c5592ab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
