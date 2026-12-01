# amazon-archives/aws-full-stack-template

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-full-stack-template
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:17:27+00:00

## Project purpose

AWS Full-Stack Template is a full-stack sample web application that creates a simple CRUD (create, read, update, delete) app, and provides the foundational services, components, and plumbing needed to get a basic web application up and running. **Try out the deployed application here**!

## Why this project is used

AWS Full-Stack Template is a full-stack sample web application that creates a simple CRUD (create, read, update, delete) app, and provides the foundational services, components, and plumbing needed to get a basic web application up and running.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, CSS, Python, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/api, @aws-amplify/auth, @aws-amplify/core, @types/graphql, @types/jest, @types/node, @types/react, @types/react-dom, @types/react-router-bootstrap, @types/react-router-dom, @types/zen-observable, bootstrap, graphql, react, react-bootstrap, react-dom, react-router-bootstrap, react-router-dom, react-scripts, typescript, zen-observable
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: assets/src/App.test.tsx, assets/src/App.tsx, assets/src/common/PropsRoute.tsx, assets/src/config.ts

## Setup and usage

- Getting started: To get AWS Full-Stack Template up and running in your own AWS account, follow these steps (if you do not have an AWS account, please see How do I create and activate a new Amazon Web Services account?):
- Getting started: 1. Log into the AWS console if you are not already.
- Getting started: *Note: If you are logged in as an IAM user, ensure your account has permissions to create and manage the necessary resources and components for this application.*
- Getting started: 2. Choose one of the **Launch Stack** buttons below for your desired AWS region to open the AWS CloudFormation console and create a new stack. AWS Full-Stack Template is supported in the following regions:
- Getting started: Region name | Region code | Launch
- Getting started: US East (N. Virginia) | us-east-1 | [](https://console.aws.amazon.com/cloudformation/home?region=us-east-1#/stacks/new?stackName=MyGoalsApp&templateURL=https://s3.amazonaws.com/aws-fullstack-template/master-fullstack.yaml)
- Getting started: US West (Oregon) | us-west-2 | [](https://console.aws.amazon.com/cloudformation/home?region=us-west-2#/stacks/new?stackName=MyGoalsApp&templateURL=https://s3.amazonaws.com/aws-fullstack-template/master-fullstack.yaml)
- Getting started: EU (Ireland) | eu-west-1 | [](https://console.aws.amazon.com/cloudformation/home?region=eu-west-1#/stacks/new?stackName=MyGoalsApp&templateURL=https://s3.amazonaws.com/aws-fullstack-template/master-fullstack.yaml)

## Limitations and caveats

- Known limitations: * The application was written for demonstration purposes and not for production use.
- Known limitations: * Validation is working properly from an end-user standpoint, but is not cleanly implemented. For instance, the submit buttons (to create a goal, update a goal, login, signup, and enter confirmation code) are disabled (as designed) when validation fails, but we added an extra helper function to support this. This issue occured when the app was upgr
- Known limitations: * In today's implementation, we have all of the Lambda functions associated with one IAM role. Ideally, each Lambda function would have its own scoped-down IAM role and policies.
- Known limitations: * Upon the first use of a Lambda function, cold start times can be slow. Once the Lambda function has been warmed up, performance will improve.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-full-stack-template/blob/master/README.md
- README SHA: 5993505942383a2ad78e7311fce551e480a7ecc9
- Manifests: assets/package.json
- Sampled source files: assets/src/App.test.tsx, assets/src/App.tsx, assets/src/common/PropsRoute.tsx, assets/src/config.ts
- Git tree state: captured
- Evidence fingerprint: 373bdb5560e68de6bab331e8909fad3a045a7af07b8245596575b5c41ad6603f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
