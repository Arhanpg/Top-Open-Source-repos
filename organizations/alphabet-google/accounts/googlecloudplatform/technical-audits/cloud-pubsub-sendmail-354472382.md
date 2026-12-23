# GoogleCloudPlatform/cloud-pubsub-sendmail

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-pubsub-sendmail
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:22:35+00:00

## Project purpose

pubsub_sendmail is a Google Cloud Function that can be triggered by a Google Cloud Pub/Sub which then sends an email using Python smtplib to the desired recipient. You can also have the email come from a static IP address by using a VPC Access Connector along with Cloud NAT.

## Why this project is used

pubsub_sendmail - Send emails from Google Cloud Pub/Sub events using a Google Cloud Function

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: click, flask, google-cloud-error-reporting
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py, deploy-pubsub-sendmail.sh

## Setup and usage

- Installation: Here are the high level steps that are needed to deploy pubsub_sendmail. This will be expanded over time.
- Installation: 1. Identify the following information regarding the mail server. The mail server provider may not have all of this information up front but gather what you can.
- Installation: >Note: Google Cloud does not allow egress on port 25. If you are told to use this port, there is often an alternative, typically 587.
- Installation: * Encryption mode (Forced, Opportunistic, none)?
- Installation: * Do you need to register an IP address with the mail server or the network firewall protecting it?
- Installation: * Does the server need to do a DNS lookup on the hostname provided during initialization (EHLO, HELO)?
- Installation: 2. Identify the additional Google Cloud information.
- Installation: * In which region do you want to deploy the function?

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-pubsub-sendmail/blob/main/README.md
- README SHA: c5a22f9cece73f47695f19ccf9a09fbd93c0a097
- Manifests: requirements.txt
- Sampled source files: main.py, deploy-pubsub-sendmail.sh
- Git tree state: captured
- Evidence fingerprint: 9bba280bd57b29fe077006b8bfaba321c7becead1f9f94aecc5788042b0ffdb0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
