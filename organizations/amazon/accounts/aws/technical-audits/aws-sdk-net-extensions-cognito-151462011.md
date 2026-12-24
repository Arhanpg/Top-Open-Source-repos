# aws/aws-sdk-net-extensions-cognito

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-sdk-net-extensions-cognito
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:16:27+00:00

## Project purpose

Amazon.Extensions.CognitoAuthentication simplifies the authentication process of Amazon Cognito User Pools for .NET developers.

## Why this project is used

An extension library to assist in the Amazon Cognito User Pools authentication process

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/Amazon.Extensions.CognitoAuthentication/CognitoAuthenticationClasses.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoDevice.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoUser.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoUserAuthentication.cs

## Setup and usage

- Getting Started: To take advantage of this library, set up an AWS account and install the AWS SDK for .NET as described in Getting Started with the AWS SDK for .NET.
- Getting Started: While this library is in development, you will need to build it manually.
- Getting Started: Create a new project in Visual Studio and add the Amazon Cognito Authentication Extension Library as a reference to the project.
- Getting Started: Using the library to make calls to the Amazon Cognito Identity Provider API from the AWS SDK for .NET is as simple as creating the necessary **CognitoAuthentication** objects and calling the appropriate **AmazonCognitoIdentityProviderClient** methods. The principal Amazon Cognito authentication objects are:
- Getting Started: - **CognitoUserPool** objects store information about a user pool, including the poolID, clientID, and other pool attributes.
- Getting Started: - **CognitoUser** objects contain a user’s username, the pool they are associated with, session information, and other user properties.
- Getting Started: - **CognitoDevice** objects include device information, such as the device key.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-sdk-net-extensions-cognito/blob/main/README.md
- README SHA: ba454985afc7482d02ba51f0f3199a5ab828c470
- Manifests: none
- Sampled source files: src/Amazon.Extensions.CognitoAuthentication/CognitoAuthenticationClasses.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoDevice.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoUser.cs, src/Amazon.Extensions.CognitoAuthentication/CognitoUserAuthentication.cs
- Git tree state: captured
- Evidence fingerprint: b4f94297e132e81a159e1b18e67d604b1c2026749ea1d03e6e65f6d1011d28f2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
