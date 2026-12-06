# aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk/blob/main/README.md)
- README blob SHA: c48c58f3f385982bd052e05495f94ec7d7f3a5c5
- README bytes captured: 6176
- README truncated at capture limit: False
- Repository ID: 315828048
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:10:56+00:00

### Short excerpt (up to 300 words)

> AWS Graviton 2(using ARM) See CONTRIBUTING for more

### README headings

- Welcome to Multiarch EKS Springboot Deployment Pipeline with CDK
- Overview
- Architecture diagram
- springboot application backend walk through
- deployment pipeline walk through
- Run the Pipeline
- Prerequisite
- Step by step guidance
- Checkout the code
- Prepare env
- Run cdk to deploy both springboot application backend and deployment pipeline
- Please make sure CodeBuild ARM support(https://aws.amazon.com/codebuild/pricing/)
- is available in the chosen region
- e.g. ./bootstrap.sh 12345678 us-east-1
- Make a note of CDK outputs
- i.e.
- backend.EKSConfigCommandxxxx
- pipeline.CodeCommitOutput
- Checkout the new codecommit respository created by CDK in step 2
- i.e. value of pipeline.CodeCommitOutput
- (make sure you are in the same filepath as in step 2 where you checkout the code)
- e.g.
- ~/environment/multiarch-eks-springboot-deployment-pipeline-with-cdk/cdk (main) $ cd ../..
- ~/environment $
- Copy source code to the new codecommit repository
- Commit source code to trigger deployment pipeline
- Config kubectl to connect to the EKS cluster created by CDK in step 2
- Check CDK output backend.EKSConfigCommandxxxx
- e.g. aws eks update-kubeconfig --name {EKS CLUSTER NAME} --region {REGION} --role-arn {EKS MASTER IAM ROLE}
- get ALB address from kubernetes cluster

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> AWS Graviton 2(using ARM)

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 14,668 |
| Java | 3,490 |
| Shell | 630 |
| Batchfile | 434 |
| Dockerfile | 263 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: attrs, aws-cdk.assets, aws-cdk.aws-acmpca, aws-cdk.aws-apigateway, aws-cdk.aws-applicationautoscaling, aws-cdk.aws-autoscaling, aws-cdk.aws-autoscaling-common, aws-cdk.aws-autoscaling-hooktargets, aws-cdk.aws-certificatemanager, aws-cdk.aws-cloudformation, aws-cdk.aws-cloudfront, aws-cdk.aws-cloudwatch, aws-cdk.aws-codebuild, aws-cdk.aws-codecommit, aws-cdk.aws-codedeploy, aws-cdk.aws-codeguruprofiler, aws-cdk.aws-codepipeline, aws-cdk.aws-codepipeline-actions, aws-cdk.aws-codestarnotifications, aws-cdk.aws-cognito
- cdk/setup.py (capture: captured)
- springbootsample/Dockerfile (capture: captured)
- springbootsample/pom.xml (capture: captured) — dependency clues: aws-secretsmanager-jdbc, commons-lang, jedis, json-simple, junit-vintage-engine, mysql-connector-java, spring-boot-maven-plugin, spring-boot-starter-parent, spring-boot-starter-test, spring-boot-starter-web, spring-jdbc, springbootsample

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 16
- Last updated: 2024-08-24T09:30:43Z
- Last pushed: 2024-12-02T21:29:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk)
- [README](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk/issues)
- [Releases](https://github.com/aws-samples/multiarch-eks-springboot-deployment-pipeline-with-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
