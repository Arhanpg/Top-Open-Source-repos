# aws-samples/amazon-cognito-unity-integration

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cognito-unity-integration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:35:37+00:00

## Project purpose

Take the undifferentiated heavy lifting out of your Unity project with this sample app, delivering an authorization and authentication layer, seamless integration with your AWS backend services, and much more for your upcoming project.

## Why this project is used

Amazon Cognito and AWS services for your next Unity VR application.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: backend/src/CdkDotnet/CdkDotnetStack.cs, backend/src/CdkDotnet/GlobalSuppressions.cs, backend/src/CdkDotnet/Program.cs, unity/aws-cognito-unity-integration/Assets/_ThirdParty/UnityMainThreadDispatcher.cs

## Setup and usage

- Getting Started: 1. **Backend Deployment:**
- Getting Started: - Navigate to the /backend folder.
- Getting Started: - Deploy CDK using dotnet build src followed by cdk deploy.
- Getting Started: - Retrieve output variables: ApiGatewayEndpoint, IdentityPool, UserPoolId, AppClientId, S3BucketName, DynamoDBTableName for next step.
- Getting Started: 2. **Unity Configuration:**
- Getting Started: - Include the necessary DLLs in the /unity/aws-cognito-unity-integration/Assets/Plugins folder.
- Getting Started: - Modify the ExternalParameters.cs file by incorporating the output variables obtained from the CDK deployment. The file is located at /unity/aws-cognito-unity-integration/Assets/Scripts/ExternalParameters.cs.
- Getting Started: - Utilize Unity Hub to open the project located in /unity/aws-cognito-unity-integration. (The project has been tested on version 2022.3.12f1.)

## Limitations and caveats

- Security Considerations: When implementing the Unity AWS integration, it's essential to prioritize security considerations. Here are some key points to keep in mind:
- IAM Role Limitations:: - Ensure IAM roles associated with your Unity application have only the necessary permissions and are not overly permissive.
- IAM Role Limitations:: - Regularly review and update IAM roles to align with the principle of least privilege.
- Network Security:: - Implement secure communication channels between Unity and AWS services. Use secure protocols and consider encryption where applicable.
- Network Security:: - Regularly review network configurations and access controls to identify and mitigate potential vulnerabilities.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cognito-unity-integration/blob/main/README.md
- README SHA: 97a1bc6d0b0c7437daa7d0b423e4cd39875c93f5
- Manifests: none
- Sampled source files: backend/src/CdkDotnet/CdkDotnetStack.cs, backend/src/CdkDotnet/GlobalSuppressions.cs, backend/src/CdkDotnet/Program.cs, unity/aws-cognito-unity-integration/Assets/_ThirdParty/UnityMainThreadDispatcher.cs
- Git tree state: captured
- Evidence fingerprint: fbc4d887b90b08d5d187de817d1599589b11bef50a5dcef6d4746b4df297a1b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
