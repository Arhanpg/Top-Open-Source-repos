# aws/aws-dotnet-messaging

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-dotnet-messaging
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:49:09+00:00

## Project purpose

The **AWS Message Processing Framework for .NET** is an AWS-native framework that simplifies the development of .NET message processing applications that use AWS services, such as Amazon Simple Queue Service (SQS), Amazon Simple Notification Service (SNS), and Amazon EventBridge. The framework reduces the amount of boiler-plate code developers need to write, allowing you to focus on your business logic when publishing and consuming messages.

## Why this project is used

An AWS-native framework that simplifies the development of .NET message processing applications that use AWS services, such as SQS, SNS, and EventBridge.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/AWS.Messaging.Lambda/DefaultLambdaMessaging.cs, src/AWS.Messaging.Lambda/Exceptions.cs, src/AWS.Messaging.Lambda/Extensions/MessageBusBuilderExtensions.cs, src/AWS.Messaging.Lambda/ILambdaMessaging.cs

## Setup and usage

- Getting started: Add the AWS.Messaging NuGet package to your project:
- Getting started: dotnet add package AWS.Messaging
- Getting started: The framework integrates with .NET's dependency injection (DI) service container. You can configure the framework during your application's startup by calling AddAWSMessageBus to add it to the DI container.
- Getting started: var builder = WebApplication.CreateBuilder(args);
- Getting started: // Register the AWS Message Processing Framework for .NET
- Getting started: builder.Services.AddAWSMessageBus(builder =>
- Getting started: // Register that you'll publish messages of type ChatMessage to an existing queue
- Getting started: builder.AddSQSPublisher ("https://sqs.us-west-2.amazonaws.com/012345678910/MyAppProd");

## Limitations and caveats

- Security: The AWS Message Processing Framework for .NET relies on the AWS SDK for .NET for communicating with AWS. Refer to the security section in the AWS SDK for .NET Developer Guide for more information. You can also find more information in AWS Message Processing Framework for .NET Developer Guide.
- Security: The framework does not log data messages sent by the user for security purposes. If users want to enable this functionality for debugging purposes, you need to call EnableMessageContentLogging() in the AWS Message Bus as follows:
- Security: builder.Services.AddAWSMessageBus(bus =>
- Security: builder.EnableMessageContentLogging();
- Security: If you discover a potential security issue, refer to the security policy for reporting information.

## Evidence and provenance

- README: https://github.com/aws/aws-dotnet-messaging/blob/main/README.md
- README SHA: 33113c642a9c6fc499573e251e4b096b3cb19e3b
- Manifests: test/AWS.Messaging.IntegrationTests/aws-emulator/Dockerfile
- Sampled source files: src/AWS.Messaging.Lambda/DefaultLambdaMessaging.cs, src/AWS.Messaging.Lambda/Exceptions.cs, src/AWS.Messaging.Lambda/Extensions/MessageBusBuilderExtensions.cs, src/AWS.Messaging.Lambda/ILambdaMessaging.cs
- Git tree state: captured
- Evidence fingerprint: 0f91fe20e18a6fc1b73e5f1e9c49571595386f661991462b36df8c50b2212338

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
