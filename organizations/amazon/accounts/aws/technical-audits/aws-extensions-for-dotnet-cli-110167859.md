# aws/aws-extensions-for-dotnet-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-extensions-for-dotnet-cli
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:32:33+00:00

## Project purpose

This repository contains AWS tool extensions to the .NET CLI. These tool extensions are focused on building .NET Core and ASP.NET Core applications and deploying them to AWS services. Many of these deployment commands are the same commands the AWS Toolkit for Visual Studio uses to perform its deployment features. This allows you to do initial deployment in Visual Studio and then easily transition from Visual Studio to the command line and automate the deployment.

## Why this project is used

Extensions to the dotnet CLI to simplify the process of building and publishing .NET Core applications to AWS services

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Go, JavaScript, Dockerfile, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/cpuguy83/go-md2man/v2, github.com/russross/blackfriday/v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: testapps/MPDeployServerless/DirectoryNodeFunction/app.js, testapps/MPDeployServerless/SingleFileNodeFunction/app.js, src/Amazon.Common.DotNetCli.Tools/AbstractCLIWrapper.cs, src/Amazon.Common.DotNetCli.Tools/AssumeRoleMfaTokenCodeCallback.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-extensions-for-dotnet-cli/blob/master/README.md
- README SHA: 4e392d4daa5d65e1cf233c4221785d1eb3d81881
- Manifests: testapps/HelloWorldWebApp/Dockerfile, src/Amazon.Lambda.Tools/BuildLambdaZip/go.mod, testapps/ImageBasedProjects/TestSimpleImageProject/Dockerfile, testapps/ImageBasedProjects/MultiStageBuildWithClassLibraries/TheFunction/Dockerfile, testapps/ImageBasedProjects/ServerlessTemplateExamples/UseDefaultDocker/Dockerfile
- Sampled source files: testapps/MPDeployServerless/DirectoryNodeFunction/app.js, testapps/MPDeployServerless/SingleFileNodeFunction/app.js, src/Amazon.Common.DotNetCli.Tools/AbstractCLIWrapper.cs, src/Amazon.Common.DotNetCli.Tools/AssumeRoleMfaTokenCodeCallback.cs
- Git tree state: captured
- Evidence fingerprint: 66d6682c19d50f0b7530f93971d31a5af41faacf10d5d7f6fcb7c0683148a438

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
