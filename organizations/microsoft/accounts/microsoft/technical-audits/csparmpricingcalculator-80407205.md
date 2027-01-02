# microsoft/CSPARMPricingCalculator

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/CSPARMPricingCalculator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:49:52+00:00

## Project purpose

The tool can be used to estimate the cost of hosting a solution in an Azure CSP subscription. It takes the ARM Template as an input and gives the estimated costs as an output. It has been built as a sample and currently estimates Virtual machine and its components including Compute hours, Storage, Network, Public IP and Software costs.

## Why this project is used

This repository contains the source code of the tool: CSPARMPricingCalculator. The tool can be used to estimate the cost of hosting the resources defined in an ARM template in an Azure CSP subscription. It has been built as a sample and currently supports Virtual machines and its components including compute hours, storage, network, public ip and software costs. The idea is to help CSP partners who are performing integration by providing the tool and source code to assist them to incorporate this feature at their end.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: CSPARMPricingCal/CSPARMPricingCalOps/CSPARMPricingCalculator.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/AADTokenDetails.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/ARMParamValue.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/ARMTemplate.cs

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: It has been built as a sample and currently supports Virtual machine and its components including compute hours, storage, network, public ip and software costs. The source code is provided to enable the CSP Partners to understand the steps and logic involved and may choose to build their own.
- Limitations: It does not support advanced scenarios of ARM templates like nested templates, copy index, etc.
- Limitations: It shows the estimates based on CSP Partner Pricing and does not include pricing of hosting any 3rd party services or margins of the CSP Partner/reseller.
- Limitations: The tool and source code is provided as a sample and no support is provided.

## Evidence and provenance

- README: https://github.com/microsoft/CSPARMPricingCalculator/blob/master/README.md
- README SHA: 1bc3f80dc09ca1a8fda6f97ba001634f2fca3f07
- Manifests: none
- Sampled source files: CSPARMPricingCal/CSPARMPricingCalOps/CSPARMPricingCalculator.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/AADTokenDetails.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/ARMParamValue.cs, CSPARMPricingCal/CSPARMPricingCalOps/DataModel/ARMTemplate.cs
- Git tree state: captured
- Evidence fingerprint: 3405dd72efd2d8b76091256029723dd9921d87ff9a4842e2034b0a9c0a56bcad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
