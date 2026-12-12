# microsoft/Agents-for-Enhanced-Customer-Care-Solution-Accelerator

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Agents-for-Enhanced-Customer-Care-Solution-Accelerator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:25:13+00:00

## Project purpose

This solution elevates customer care with an AI-powered Contact Center by identifying customer intent, creating dynamic action plans, leveraging organizational knowledge and providing customer specific AI insights which lead to increased customer satisfaction. The solution leverages Copilot Studio, Dynamics 365 Contact Center, Power Platform and Azure Maps.

## Why this project is used

Solution Accelerator to show how to deploy an Agent configured in a voice channel to streamline contact center operations.

## Core features

- **Identify customer intent**: **Identify customer intent**
  - Evidence: README.md#Key features
- **Create dynamic action plans**: **Create dynamic action plans**
  - Evidence: README.md#Key features
- **Orchestrate multi-step tasks**: **Orchestrate multi-step tasks**
  - Evidence: README.md#Key features
- **Organization specific knowledge**: **Organization specific knowledge**
  - Evidence: README.md#Key features
- **Customer specific AI insights**: **Customer specific AI insights**
  - Evidence: README.md#Key features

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

No setup information established.

## Limitations and caveats

- Security guidelines: This template uses Azure Key Vault to store the credentials for Azure Maps. You can find more details in section 1.9 of deployment guide.
- Security guidelines: You may want to ensure that you configure any Copilot Studio actions, and any Connections used in Power automate flows, to use the authentication that is appropriate for your organization and scenario.
- Security guidelines: Depending on your desired security model, you may wish to select user authentication for actions rather than agent author authentication. For power automate flows, you may wish to configure connections to use the credentials of run-only users, or with a specific connection that you create.
- Security guidelines: Please note that this solution leverages a custom Dataverse table called 'Cell Data Usage' which stores sample data usage of customers. Creation of a security role to manage Case, Contact, and Cell Data Usage table access for end users is recommended based on organizational best practices and needs.
- Security guidelines: See these resources for more details on setting up authentication:
- Security guidelines: * Configure user authentication for actions
- Security guidelines: * Manage owners and users in your flows with Power automate

## Evidence and provenance

- README: https://github.com/microsoft/Agents-for-Enhanced-Customer-Care-Solution-Accelerator/blob/main/README.md
- README SHA: d85aa280cdbb687bd9d9bf2495078f26386c7ce7
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 784a11a4c54dabe366c79db872f582305e0e45631f06e2841de96087caa3476b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
