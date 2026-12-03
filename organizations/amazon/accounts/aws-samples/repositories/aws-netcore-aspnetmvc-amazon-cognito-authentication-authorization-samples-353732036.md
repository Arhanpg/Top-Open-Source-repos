# aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples/blob/main/README.md)
- README blob SHA: aafa03247ed19d89cec842bbffc5c9e0cb67d4fe
- README bytes captured: 16685
- README truncated at capture limit: False
- Repository ID: 353732036
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Code Samples using .NET and AWS Services: This sample application explores how you can quickly build Role Based Access Controls (RBAC) and Fine Grained Access Controls (FGAC) using Amazon Cognito UserPools and Amazon Cognito Groups for authenticating and authorizing users in an ASP.NET MVC web application built using .NET Core.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T10:54:26+00:00

### Short excerpt (up to 300 words)

> Overview ======== This walkthrough See CONTRIBUTING for more

### README headings

- Step 1: Open the AWS Console, navigate to the Cognito UI and click Manage User Pools
- Step 2: Next click Create User Pool
- Step 3: Enter “NetCoreDemoAppUsers” for the Pool Name and click Review Defaults
- Step 4: Click on Add app client
- Step 5: Click on Add app client
- Step 7: Click Return to pool details
- Step 8: Click Create Pool
- Step 9: Review the pool settings and copy the Pool id into the text editor and you will need this to configure your .NET App
- Step 10:Next, select the User Pool, that you've created from the previous step and under General Settings --> Users and Groups, create a group called "Admin" as shown in the screenshot below
- Step 10: Go to App Client Settings, check the options highlighted and copy the ClientID and paste it in the text editor, we’ll use it when we configure the .NET App
- Step 11: When finished with the above step, click return to pool details
- Step 12: Go to App client settings under App Integration, and check the following
- Step 13: Review the above steps and click save changes to apply the settings
- Step 14: Go to Domain name under App Integration, and enter the domain prefix and click to save changes
- Step 15: Download the project from S3 bucket or github.
- Step 15a: Open Visual Studio 2019, click FileOpenProject/Solution
- Step 16: Right click the project and build it and it should build without any errors.
- Step 17: In the appsettings.json file, under the AuthenticationCognito section, provide values as below.
- Step 18: OpenID Connect Configuration
- Step 19: Authentication Middleware Configuration
- Step 20: Now we are ready to browse the site and test our configuration. From Step 16, in visual studio, run the application by selecting Debug Start without Debugging as shown below
- Step 21: Once the application is running and you can view it in the browser, click the Products menu item in the top navigation bar. This is just a placeholder link to simulate the sign-in and sign up experience using Amazon Cognito.
- Step 22: The above step will trigger the OpenID Sign-in workflow and will display the Amazon Cognito hosted UI for sign-in and sign-up process. As mentioned earlier, you can customize this but this is outside the scope of this exercise.
- Step 23: As we don’t have a login, click the sign up link to register the user by entering the following information username, email, and password and click sign up
- Step 24: Once the sign-up process is complete, you can login to the site like below
- Step 25: You can view all the users in Amazon Cognito as shown below.
- Step 26: Similar to the previous step, create another user and assign this user to the Cognito Group - Admin that you've created in Step 10.
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Overview ======== This walkthrough

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 16,944 |
| HTML | 6,780 |
| CSS | 1,417 |
| JavaScript | 230 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- AWS.Samples.Amazon.Cognito.Authentication.Demo.csproj (capture: captured)
- AWS.Samples.Amazon.Cognito.Authentication.Demo.sln (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 8
- Last updated: 2025-06-02T06:27:21Z
- Last pushed: 2022-10-20T10:46:57Z
- Topics: aws, aws-cognito, aws-cognito-csharp, netcore, policy-management, rbac-management

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples)
- [README](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples/issues)
- [Releases](https://github.com/aws-samples/aws-netcore-aspnetmvc-amazon-cognito-authentication-authorization-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
