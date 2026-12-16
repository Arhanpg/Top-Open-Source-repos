# amazon-archives/reinvent2019-arc321-builders-workshop

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/reinvent2019-arc321-builders-workshop
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T22:00:55+00:00

## Project purpose

---

## Why this project is used

---

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-ecr, @aws-cdk/aws-ecs, @aws-cdk/aws-ecs-patterns, @aws-cdk/core, @aws-cdk/custom-resources, @types/jest, aws-cdk, jest, path, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/aws_endpoint_proxy_cdk-stack.ts, bin/aws_endpoint_proxy_cdk.ts

## Setup and usage

- Getting Started: If you do not have an existing Cloud9 environment go ahead and set one up following the AWS Cloud9 Cloud Based IDE QuickStart
- Getting Started: Once you have started your Cloud9 enviornment, please run the following command in the terminal pane to install the CDK toolkit and the SDK references we will be using
- Getting Started: npm install -g aws-cdk
- Getting Started: Now we are ready to start building the solution.
- Getting Started: Here is the architecture diagram of what we will to be building with CDK:
- Getting Started: Let's create a working directory and to clone our repository in our Cloud9 instance with with the following commands.
- Getting Started: mkdir cdk-workshop && cd cdk-workshop
- Getting Started: git clone https://github.com/aws-samples/reinvent2019-arc321-builders-workshop.git

## Limitations and caveats

- Security Group: Next we will add a Security Group to control access to our Fargate Task.
- Security Group: const securityGroup = new ec2.SecurityGroup(this, "TaskSecurityGroup", {
- Security Group: securityGroup.addIngressRule(ec2.Peer.ipv4("192.168.0.0/16"), ec2.Port.tcp(80))
- Security Group: securityGroup.addIngressRule(ec2.Peer.ipv4("172.16.0.0/12"), ec2.Port.tcp(80))
- Security Group: securityGroup.addIngressRule(ec2.Peer.ipv4("10.0.0.0/8"), ec2.Port.tcp(80))
- Security Group: As Squid works with port 3128, we'll change our code so that our security group listen to port 3128 instead of 80.

## Evidence and provenance

- README: https://github.com/amazon-archives/reinvent2019-arc321-builders-workshop/blob/master/README.md
- README SHA: cadd4fba40937c804622797f0d4dc772ff49bec2
- Manifests: package.json, docker-image/Dockerfile
- Sampled source files: lib/aws_endpoint_proxy_cdk-stack.ts, bin/aws_endpoint_proxy_cdk.ts
- Git tree state: captured
- Evidence fingerprint: 84cb114f066501d70de2a14ecb1ba752c6bec8a026091c31a6fbe0c7ed859207

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
