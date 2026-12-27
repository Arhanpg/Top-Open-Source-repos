# aws-samples/amazon-ec2-mac-mdm-enrollment-automation

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ec2-mac-mdm-enrollment-automation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:13:00+00:00

## Project purpose

enroll-ec2-mac is an AppleScript made to **automatically enroll** Amazon Web Services Elastic Compute Cloud (EC2) Mac instances into a **mobile device management (MDM)** solution. enroll-ec2-mac is made to ensure the MDM “pairing“ relationship isn't broken for MDM enrollment. Without that pairing, an EC2 Mac instance isn’t able to ”listen“ for new or updated profiles from the MDM server. enroll-ec2-mac performs all of this without any user interaction after AMI configuration (as per the instructions below). Included are subroutines to automate the issuance and retrieval of **Jamf** and more MDM enrollment providers profiles below.

## Why this project is used

enroll-ec2-mac is a script to automatically enroll Amazon EC2 Mac instances into MDM. API calls for Jamf Pro are included, as are templates for credential setup.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: AppleScript, HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: random-admin-credentials.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ec2-mac-mdm-enrollment-automation/blob/main/README.md
- README SHA: f4e4db30ffbb5130de45b8a1444f04ce9a27756b
- Manifests: none
- Sampled source files: random-admin-credentials.sh
- Git tree state: captured
- Evidence fingerprint: b9ebec8b45b6ae2a6dbc9b6b83bc8a8dfeec8f58a7201dbf7bdeba081864bb2e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
