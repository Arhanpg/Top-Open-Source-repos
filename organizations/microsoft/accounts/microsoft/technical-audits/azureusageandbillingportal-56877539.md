# microsoft/AzureUsageAndBillingPortal

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureUsageAndBillingPortal
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:03:40+00:00

## Project purpose

This project is not currently being maintained. We recommend taking a look at the latest Azure Billing API information here. You can also take a look at the available partner solutions and the all up documentation on Azure Billing and Cost Management.

## Why this project is used

This web application solution enables you to monitor the usage and billing for any Azure subscriptions you have access to.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Less, C#, HTML, TSQL, PowerShell, CSS, ASP.NET
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Commons/ADALTokenCache.cs, Commons/AzureADGraphAPIUtil.cs, Commons/AzureResourceManagerUtil.cs, Commons/DataAccess.cs

## Setup and usage

- Azure Usage and Billing Insights (AUBI) Portal: This project is designed to retrieve the usage details of all Azure services in a specific Azure subscription(s). Using PowerBI dashboard, one can retrieve up to date billing data (Azure service usage details) of a subscription that is registered to the system.
- Azure Usage and Billing Insights (AUBI) Portal: First, any user with an active azure subscription has to register their subscription with the system through the registration website. To get registered, only the subscription owner's Microsoft ID (i.e. email address that ends with Hotmail.com, outlook.com etc.) or an organization ID (i.e. email address that ends with microsoft.com, fabrikam.com et
- Azure Usage and Billing Insights (AUBI) Portal: Once the subscription is registered, the system automatically retrieves the past 3 years (adjustable parameter) usage data and allows it to be viewed by a PowerBI dashboard.
- Azure Usage and Billing Insights (AUBI) Portal: Additionally, every day at UTC 00:00 o’clock, the system automatically retrieves the previous day’s usage and billing data for each registered subscription in the system. By doing this, it keeps all records up to date on a daily basis.
- Azure Usage and Billing Insights (AUBI) Portal: There is always a 1-day delay (currently you can’t retrieve the past few hours’ data immediately because the main Azure system collects all data from different datacenters within different time zones) on the data presented through PowerBI.
- Azure Usage and Billing Insights (AUBI) Portal: This system consists of the following services:
- Azure Usage and Billing Insights (AUBI) Portal: - One public **website** called Registration where any user can provide access to the site and register their Azure subscriptions.
- Azure Usage and Billing Insights (AUBI) Portal: - One **website** called Dashboard, where only authenticated users can see the list of registered subscriptions and trigger a job to re-generate up to date billing data in case of any inconsistency.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureUsageAndBillingPortal/blob/master/README.md
- README SHA: b1a3133acf5a7019083f9e926364a043e3138676
- Manifests: none
- Sampled source files: Commons/ADALTokenCache.cs, Commons/AzureADGraphAPIUtil.cs, Commons/AzureResourceManagerUtil.cs, Commons/DataAccess.cs
- Git tree state: captured
- Evidence fingerprint: 1a2c7c1b7e0346250e79cc684af347a88ae7d3ad5ba1209ff02e55ca19aa775a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
