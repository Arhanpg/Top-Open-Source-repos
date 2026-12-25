# aws-samples/amazon-cognito-passwordless-auth

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cognito-passwordless-auth
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:29:37+00:00

## Project purpose

> NOTE: This is an AWS solution to add Passwordless support to Amazon Cognito using custom auth flows. However, Amazon Cognito launched native Passwordless support in November 2024 (see launch blog) and of course using native functionality should be preferred. > > The solution here may yet be of use to you for these reasons: > > - It supports usernameless FIDO2 sign-in (using discoverable credentials) > - It gives you full control of the FIDO2 parameters that are used for the authentication. For example to turn on extensions (such as credProps), or to allow credentials that's don't require userVerification but only user presence. > - This solution works in the lowest Cognito pricing tier. > - Magic links and SMS based Step-Up auth are not yet natively available and this solution shows how to do it. > - Lastly this solution can be used as a demonstration of how FIDO2 works; it may be help

## Why this project is used

Passwordless authentication with Amazon Cognito: FIDO2 (WebAuthn, support for Passkeys), Magic Link, SMS OTP Step Up

## Core features

- A **CDK** construct that deploys an **Amazon Cognito User Pool** with Custom Authorization configured to support the passwordless authentication flows (includes: A **CDK** construct that deploys an **Amazon Cognito User Pool** with Custom Authorization configured to support the passwordless authentication flows (includes other AWS Services needed, notably **DynamoDB** and **HTTP API**).
  - Evidence: README.md#Notable Features
- **Web** functions to use in your Web Apps, to help implement the corresponding front-end.: **Web** functions to use in your Web Apps, to help implement the corresponding front-end.
  - Evidence: README.md#Notable Features
- **React** and **React Native** **hooks**, to make it even easier to use passwordless authentication in React and React Native.: **React** and **React Native** **hooks**, to make it even easier to use passwordless authentication in React and React Native.
  - Evidence: README.md#Notable Features
- **React** prebuilt **components** that you can drop into your webapp to get started with something that works quickly, as a basis for further development.: **React** prebuilt **components** that you can drop into your webapp to get started with something that works quickly, as a basis for further development.
  - Evidence: README.md#Notable Features
- This library is built from the ground up in **plain TypeScript** and has **very few dependencies** besides aws-sdk and aws-cdk-lib. Most batteries are included:: This library is built from the ground up in **plain TypeScript** and has **very few dependencies** besides aws-sdk and aws-cdk-lib. Most batteries are included:
  - Evidence: README.md#Notable Features
- The **Magic Link** back-end implementation has no dependencies: The **Magic Link** back-end implementation has no dependencies
  - Evidence: README.md#Notable Features
- The **FIDO2** back-end implementation only depends on cbor: The **FIDO2** back-end implementation only depends on cbor
  - Evidence: README.md#Notable Features
- The **SMS Step-Up Auth** back-end implementation only depends on aws-jwt-verify: The **SMS Step-Up Auth** back-end implementation only depends on aws-jwt-verify
  - Evidence: README.md#Notable Features
- The (plain) **Web client** implementation has no dependencies: The (plain) **Web client** implementation has no dependencies
  - Evidence: README.md#Notable Features
- The **React** Web client implementation only has a peer dependency on react itself: The **React** Web client implementation only has a peer dependency on react itself
  - Evidence: README.md#Notable Features
- The **React Native** client implementation only depends on react-native-passkey: The **React Native** client implementation only depends on react-native-passkey
  - Evidence: README.md#Notable Features
- This library is **fully compatible** with **AWS Amplify** (JS library, aws-amplify), however it does **_not_** require AWS Amplify. If you just need Auth, this : This library is **fully compatible** with **AWS Amplify** (JS library, aws-amplify), however it does **_not_** require AWS Amplify. If you just need Auth, this library should be all you need, but you can use AWS Amplify at the same time for any other features (and even for Auth too, as they can co-operate). See Usage with AWS Amplify.
  - Evidence: README.md#Notable Features
- The custom authentication implementations are also exported as separate functions, so you can **reuse** the code, **configure** them and **tailor** them in your: The custom authentication implementations are also exported as separate functions, so you can **reuse** the code, **configure** them and **tailor** them in your own Custom Auth Functions. For example, you can use a custom JavaScript function to generate the HTML and Text contents of the e-mail with the Magic Links.
  - Evidence: README.md#Notable Features

## Technology stack

- Languages: TypeScript, CSS, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-kms, @aws-sdk/client-lambda, @aws-sdk/client-ses, @aws-sdk/client-sns, @aws-sdk/lib-dynamodb, @cloudscape-design/global-styles, @rollup/plugin-node-resolve, @types/aws-lambda, @types/node, @types/react, @types/react-dom, @types/tap, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, amazon-cognito-passwordless-auth, aws-cdk-lib, aws-jwt-verify, cbor, cdk-nag, constructs, esbuild, eslint, eslint-plugin-header, eslint-plugin-import, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-security, prettier, react, react-dom, s3-spa-upload, ts-node, typescript, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/custom-auth/index.ts, client/index.ts, client/react/index.ts, cdk/lib/cognito-passwordless.ts

## Setup and usage

- Installation: We've wrapped the sample code in an NPM package for convenient installation and use:
- Installation: npm install amazon-cognito-passwordless-auth
- Installation: The installation contains both the AWS CDK code as well as the front-end code to go with it.
- Basic Usage: Create a CDK stack, instantiate the Passwordless CDK construct, and deploy. This will deploy all necessary AWS components, such as AWS Lambda triggers that implement custom authentication flows.
- Basic Usage: import * as cdk from "aws-cdk-lib";
- Basic Usage: import { Construct } from "constructs";
- Basic Usage: import { Passwordless } from "amazon-cognito-passwordless-auth/cdk";
- Basic Usage: class SampleTestStack extends cdk.Stack {

## Limitations and caveats

- Security: See CONTRIBUTING for more information.
- Other Security Best Practices: This sample solution is secure by default. However, you should consider matching the security posture to your requirements, that might be stricter than the defaults:
- Other Security Best Practices: - Enable KMS encryption on DynamoDB tables (default: uses DynamoDB default encryption)
- Other Security Best Practices: - Set CloudWatch log retention in accordance to your requirements (default: logs never expire)
- How have you tested the security posture of this solution?: If you use this solution, YOU must review it and be your own judge of its security posture.
- How have you tested the security posture of this solution?: Having said that, you should know that this solution was written by Amazon Cognito experts from AWS. We have run it through multiple internal reviews. We've used it for several of our projects. Amazon's application security team has reviewed and pentested it.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cognito-passwordless-auth/blob/main/README.md
- README SHA: d2d8b7292770d7560718d35f8440910380ccde73
- Manifests: package.json, end-to-end-example/cdk/package.json, end-to-end-example/client/package.json
- Sampled source files: cdk/custom-auth/index.ts, client/index.ts, client/react/index.ts, cdk/lib/cognito-passwordless.ts
- Git tree state: captured
- Evidence fingerprint: b50f8052c8493c220bec857186739f15de80d5a2f9855aced0286bcba16e76b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
