# SAP-samples/partner-reference-application-joule-a2a-agent-workshop

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/partner-reference-application-joule-a2a-agent-workshop
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:21:05+00:00

## Project purpose

This repository contains the material for building a **Joule A2A (Agent-to-Agent) Agent** that connects SAP Joule to the multi-tenant CAP application using the A2A protocol and Model Context Protocol (MCP).

## Why this project is used

Code repositories, partner training exercises and step-by-step tutorials to build AI code agents and integrate with Joule for Side by Side BTP CAP application.

## Core features

- It is a set of YAML configuration files (capability.sapdas.yaml, da.sapdas.yaml, function definitions, and scenario definitions) that describe what the agent ca: It is a set of YAML configuration files (capability.sapdas.yaml, da.sapdas.yaml, function definitions, and scenario definitions) that describe what the agent can do.
  - Evidence: README.md#Joule Capability
- The **capability** tells Joule: *"There is an external agent that can answer questions about poetry slams"* — including example utterances, function signatures,: The **capability** tells Joule: *"There is an external agent that can answer questions about poetry slams"* — including example utterances, function signatures, and routing rules.
  - Evidence: README.md#Joule Capability
- Capabilities are deployed using the **Joule CLI** (@sap/joule-cli), which pushes the definitions into the Joule DAS back end.: Capabilities are deployed using the **Joule CLI** (@sap/joule-cli), which pushes the definitions into the Joule DAS back end.
  - Evidence: README.md#Joule Capability
- At runtime, Joule uses the capability metadata to match user intents and route requests to the correct agent endpoint using SAP BTP destinations.: At runtime, Joule uses the capability metadata to match user intents and route requests to the correct agent endpoint using SAP BTP destinations.
  - Evidence: README.md#Joule Capability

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

- Getting Started (Exercise 0) — Environment Setup: Set up your local development tools and SAP BTP landscape before building the agent.
- Getting Started (Exercise 0) — Environment Setup: - Setup of Local Environment — Install Node.js, VS Code, Claude Code, CF CLI, MBT, CDS DK, Joule CLI, and clone the Joule A2A Agent Toolkit
- Getting Started (Exercise 0) — Environment Setup: - Setup of Joule and SAP Build Work Zone — Configuration of SAP Build Work Zone and Joule, including integration of Joule with SAP Build Work Zone and enabling Joule functionality within the site (already preconfigured for this workshop for your convenience).
- Getting Started (Exercise 0) — Environment Setup: - Notes - A centralized location to store important details, such as service bindings and configuration values, for easy reference throughout the workshop.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/partner-reference-application-joule-a2a-agent-workshop/blob/main/README.md
- README SHA: 8907d4bdb26304479698fbc6bfbfe293f2992aae
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 6592160754d07ad8c01a9bae36f384b03b47d2c425255e00a395ac78c2fe324e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
