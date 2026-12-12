# aws-samples/Transfers_from_Legacy_Platform_into_Amazon_Connect

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Transfers_from_Legacy_Platform_into_Amazon_Connect
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:00:27+00:00

## Project purpose

Customers migrating from an existing on premises platform or CCaaS solution may need to transfer calls from that legacy platform to Amazon Connect while maintaining context. Maintaining context when transferring calls between platforms ensures that customers aren’t having to re-enter information that has been captured in the legacy platform. Maintaining context when transferring calls between platforms reduces customer effort and improves customer experience by not making customers start over when the call is transferred between platforms. The recommended pattern to accomplish this with Amazon Connect is a technique known as rolling DNIS where a pool of phone numbers are claimed within Amazon Connect that can be used as a unique identifier for these transfers. Customers can use either direct dial(DID) or toll-free numbers(TFN). TFN offer carrier resiliency, but do have a slightly higher 

## Why this project is used

Customers migrating from an existing on premises platform or CCaaS solution may need to transfer calls from that legacy platform to Amazon Connect while maintaining context. Maintaining context when transferring calls between platforms ensures that customers aren’t having to re-enter information that has been captured in the legacy platform. Maintaining context when transferring calls between platforms reduces customer effort and improves customer experience by not making customers start over when the call is transferred between platforms. The recommended pattern to accomplish this with Amazon Connect is a technique known as rolling DNIS where a pool of phone numbers are claimed within Amazon Connect that can be used as a unique identifier for these transfers. Customers can use either direct dial(DID) or toll-free numbers(TFN). TFN offer carrier resiliency, but do have a slightly higher 

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: IvrTest/rollingDnisShim_py.py, Resource/rollingDnis_py.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/Transfers_from_Legacy_Platform_into_Amazon_Connect/blob/main/README.md
- README SHA: 27292f26d15664504767c5d33e78249b523e5838
- Manifests: none
- Sampled source files: IvrTest/rollingDnisShim_py.py, Resource/rollingDnis_py.py
- Git tree state: captured
- Evidence fingerprint: 7389e33ac1580bc38424ff98ffded4f0f4cff4cc47b551a1a31b4a2ab1b983ec

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
