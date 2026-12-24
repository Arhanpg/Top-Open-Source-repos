# aws-samples/amazon-cognito-aspnetcore-webapp-for-serverless

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cognito-aspnetcore-webapp-for-serverless
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:24:35+00:00

## Project purpose

In this workshop, you'll deploy a serverless web application based on AspNetCore that leverages the Amazon Cognito Hosted UI for sign-up and sign-in. During the sign-in process, the AspNetCore application receives an identity token from Amazon Cognito, which is processed by the standard DotNetCore OpenIdConnect library. The AspNetCore WebApp will interface with a serverless DotNet backend via a RESTful web service call. The erverless DotNet backend is exposed via Amazon API Gateway. Its authentication expects the same identity token of the signed-in user who logged into the AspNetCore WebApp, hence providing authentication enforcement and seamless integration with Amazon Cognito.

## Why this project is used

Code and walkthrough labs to set up an asp.netcore serverless solution that integrates with Amazon Cognito and AWS X-Ray.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lab-2-openid/Startup.cs, lab-3-backend/Function.cs, lab-4-alltogether/Customers.cshtml.cs, lab-4-alltogether/Index.cshtml.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cognito-aspnetcore-webapp-for-serverless/blob/master/README.md
- README SHA: 498905b424f08627c16c9c7eae1522691bec82c5
- Manifests: none
- Sampled source files: lab-2-openid/Startup.cs, lab-3-backend/Function.cs, lab-4-alltogether/Customers.cshtml.cs, lab-4-alltogether/Index.cshtml.cs
- Git tree state: captured
- Evidence fingerprint: db37c60d7add7a5a60c8681ef0c68f44bc70b7f09545860c43d929dc7d55914e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
