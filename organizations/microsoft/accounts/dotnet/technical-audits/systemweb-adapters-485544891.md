# dotnet/systemweb-adapters

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/systemweb-adapters
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:55:30+00:00

## Project purpose

This project provides a collection of adapters that help migrating from System.Web.dll based ASP.NET projects to ASP.NET Core projects. The adapters currently include:

## Why this project is used

This project provides a collection of adapters that help migrating from System.Web.dll based ASP.NET projects to ASP.NET Core projects. The adapters currently include:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, Shell, Python, CMake, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthFramework/Scripts/modernizr/src/Modernizr.min.js, samples/AuthRemoteIdentity/AuthRemoteIdentityCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Known Limitations: Below are some of the limitations of the APIs in the adapters. These are usually due to building off of types used in ASP.NET Core that cannot fully implement the shape of the API in ASP.NET Framework. In the future, analyzers may be used to flag usage to recommend better patterns.
- Known Limitations: - A number of APIs in System.Web.HttpContext are exposed as NameValueCollection instances. In order to reduce copying, many of these are implemented on ASP.NET Core using the core containers. This makes it so that for many of these collections, Get(int) (and any API that requires that such as .Keys or .GetEnumerator()) are unavailable as most of th
- Reporting security issues and bugs: Security issues and bugs should be reported privately, via email, to the Microsoft Security Response Center (MSRC) secure@microsoft.com. You should receive a response within 24 hours. If for some reason you do not, please follow up via email to ensure we received your original message. Further information, including the MSRC PGP key, can be found i

## Evidence and provenance

- README: https://github.com/dotnet/systemweb-adapters/blob/main/README.md
- README SHA: 922bd6105aab0427d473aadc57808eb6779c616d
- Manifests: none
- Sampled source files: samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, samples/AuthRemoteFormsAuth/AuthRemoteFormsAuthFramework/Scripts/modernizr/src/Modernizr.min.js, samples/AuthRemoteIdentity/AuthRemoteIdentityCore/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js
- Git tree state: captured
- Evidence fingerprint: c805ece90ec705a598b1b4d40848238135ba9b27e9de87edb1e80162717c3dcb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
