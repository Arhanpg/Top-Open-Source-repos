# amazon-archives/aws-sdk-xamarin

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-sdk-xamarin
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:49:28+00:00

## Project purpose

**The AWS Mobile SDK Xamarin Beta has been updated to an official Developer Preview release and can be located as a part of the AWS .NET SDK.** The Source is located [https://github.com/aws/aws-sdk-net][1]. With the update and migration of the AWS Mobile SDK for Xamarin into the AWS .NET SDK it has also been modularized by services, therefore the NuGet packages for the individual AWS services can be retrieved here: [https://github.com/aws/aws-sdk-net#nuget-packages][2] This SDK repo is now for historical purposes only and was last updated 05/2015. For current AWS Xamarin SDK functionality, please leverage links and information provided at links above.

## Why this project is used

AWS Mobile SDK for Xamarin (Beta)

## Core features

- Included iOS Unified library in addition to Classic iOS project for iOS 64 Apple requirement and Xamarin Unified API. iOS project is Unified API to be used with: Included iOS Unified library in addition to Classic iOS project for iOS 64 Apple requirement and Xamarin Unified API. iOS project is Unified API to be used with iOS 64 and iOS-Classic is classic Xamarin library API.
  - Evidence: README.md#Highlights
- **Amazon Cognito (Identity)**: With Amazon Cognito, you can create unique end user identifiers for accessing AWS cloud services by using public login providers : **Amazon Cognito (Identity)**: With Amazon Cognito, you can create unique end user identifiers for accessing AWS cloud services by using public login providers such as Amazon, Facebook, and Google, or by using your own user identity system and generate temporary, limited-privilege credentials for accessing AWS resources eliminating the need to embed AWS credentials in the app. With Amazon Cognito Identity, you can also set granular access permissions on your existing AWS resources.
  - Evidence: README.md#Highlights
- **Amazon Cognito (Sync)**: With Amazon Cognito, allows you to store user data for your apps, such as user preferences and game state, in the Amazon Cognito sync: **Amazon Cognito (Sync)**: With Amazon Cognito, allows you to store user data for your apps, such as user preferences and game state, in the Amazon Cognito sync store. You can then sync this data across a user’s devices to help make their experience consistent across their devices. Updated in v2 of SDK.
  - Evidence: README.md#Highlights
- **Amazon S3 Cloud Storage**: Amazon S3 provides a simple web-services interface to store and retrieve any amount of data, at any time, from anywhere on the web.: **Amazon S3 Cloud Storage**: Amazon S3 provides a simple web-services interface to store and retrieve any amount of data, at any time, from anywhere on the web.. The AWS Mobile SDK for Xamarin helps you access Amazon S3 from your mobile app while optimizing for performance and reliability. It hides the complexity of transferring files behind an extremely simple API. Whenever possible, uploads are broken up into multiple pieces, so that several pieces can be sent in parallel to provide better thr
  - Evidence: README.md#Highlights
- **Amazon DynamoDB (NoSQL Database)**: Amazon DynamoDB is a fast, fully managed NoSQL database service that makes it simple and cost-effective to store and retri: **Amazon DynamoDB (NoSQL Database)**: Amazon DynamoDB is a fast, fully managed NoSQL database service that makes it simple and cost-effective to store and retrieve any amount of data, and serve any level of request traffic. The Object Persistence Framework in the AWS Mobile SDK for Xamarin, eliminates the need for application-level data conversions and custom middle-ware solutions by mapping .NET classes to Amazon DB items to store and retrieve data.
  - Evidence: README.md#Highlights
- **Amazon SNS Mobile Push**: Amazon SNS Mobile Push is a fast, flexible, fully managed push messaging service. Amazon SNS makes it simple and cost-effective to p: **Amazon SNS Mobile Push**: Amazon SNS Mobile Push is a fast, flexible, fully managed push messaging service. Amazon SNS makes it simple and cost-effective to push notifications to Apple, Google, Fire OS, and Windows devices, as well as Android devices in China with Baidu Cloud Push.
  - Evidence: README.md#Highlights
- **AWS Lambda (preview)**: [AWS Lambda][3] is a AWS Lambda is a compute service that runs your code in response to events and automatically manages the compute r: **AWS Lambda (preview)**: [AWS Lambda][3] is a AWS Lambda is a compute service that runs your code in response to events and automatically manages the compute resources for you, making it easy to build applications that respond quickly to new information. Newly added in v2 of the SDK
  - Evidence: README.md#Highlights
- **AWS Key Management Service (KMS)**: AWS Key Management is a managed service that makes it easy for you to create and control the encryption keys used to encry: **AWS Key Management Service (KMS)**: AWS Key Management is a managed service that makes it easy for you to create and control the encryption keys used to encrypt your data, and uses Hardware Security Modules (HSMs) to protect the security of your keys. Newly added in v2 of the SDK.
  - Evidence: README.md#Highlights

## Technology stack

- Languages: C#, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingClient.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingConfig.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingException.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/IAmazonAutoScaling.cs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-sdk-xamarin/blob/master/README.md
- README SHA: 0d8ebc06bbaa50eaac59a6d33ad5590318ec956e
- Manifests: none
- Sampled source files: AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingClient.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingConfig.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/AmazonAutoScalingException.cs, AWS.XamarinSDK/AWSSDK_Android/Amazon.AutoScaling/IAmazonAutoScaling.cs
- Git tree state: captured
- Evidence fingerprint: bd356fe214001e86dd3c805b80da17970ce37f1f622f42cefcbb7315f309cc73

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
