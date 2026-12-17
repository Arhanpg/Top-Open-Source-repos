# aws-samples/ai-web-application-using-amazon-ecs-and-amazon-sagemaker

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/ai-web-application-using-amazon-ecs-and-amazon-sagemaker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:19:54+00:00

## Project purpose

Amazon ECS와 Amazon SageMaker를 이용해서 꽃 이미지 분류를 위한 AI 웹 애플리케이션을 마이크로서비스 아키텍처(MSA)로 구축하는 방법을 소개합니다. 그리고 AWS CodePipeline과 Amazon SageMaker Pipelines를 이용해서 CI/CD를 구축하여 서비스를 민첩하게 운영하는 방법도 함께 소개합니다.

## Why this project is used

Amazon ECS와 Amazon SageMaker를 이용해서 꽃 이미지 분류를 위한 AI 웹 애플리케이션을 마이크로서비스 아키텍처(MSA)로 구축하는 방법을 소개합니다. 그리고 AWS CodePipeline과 Amazon SageMaker Pipelines를 이용해서 CI/CD를 구축하여 서비스를 민첩하게 운영하는 방법도 함께 소개합니다.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, TypeScript, JavaScript, HTML, Shell, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, body-parser, boto3, constructs, ejs, express, fastapi, gunicorn, jest, multer, pillow, pydantic, python-multipart, request, source-map-support, tensorflow, ts-jest, ts-node, typescript, uvicorn
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: was/app/main.py, web/app/app.js, cdk-ai-wep-application/lib/cdk-ai-wep-application-stack.ts, ml/src/deploy.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security Group 생성: AWS ECS에서 구동되는 Web 서비스에 적용할 보안 그룹과 서비스 앞에서 트래픽을 분산할 로드 배런서에 적용할 보안 그룹을 생성합니다. 먼저 로드 밸런서에 적용할 보안 그룹을 생성합니다. EC2 콘솔로 이동 후 왼쪽 메뉴에서 Security Groups를 선택합니다. 그리고 Create security group 버튼을 눌러서 보안 그룹 생성을 시작합니다. Security group name은 app-web-alb-sg로 지정합니다. VPC는 처음 생성한 app-vpc를 선택합니다. 외부와 HTTP 통신을 위해서 80 포트를 인바운드 값으로 허용하고 Source로 Anywhere를 선택합니다. 구성을 완료한 다음에 
- Security Group 생성: 다음으로 ECS 서비스에 적용할 보안 그룹을 생성합니다. Security group name 은 app-web-sg로 지정합니다. VPC는 처음 생성한 app-vpc를 선택합니다. 8000 포트 트래픽을 인바운드 값으로 허용하고 Source로 방금 생성한 app-web-alb-sg를 선택합니다. 구성을 완료한 다음에 Create security group 버튼을 눌러서 보안 그룹을 생성합니다.
- Security Group 생성: 기다리면 다음과 같이 두 개의 보안 그룹이 생성된 것을 확인할 수 있습니다. 보기 편하게 Name 값을 Security Group Name 과 동일하게 변경합니다.
- Security Group 생성: AWS ECS에서 구동되는 WAS 서비스에 적용할 보안 그룹과 서비스 앞에서 트래픽을 분산할 로드 배런서에 적용할 보안 그룹을 생성합니다. 먼저 로드 밸런서에 적용할 보안 그룹을 생성합니다. EC2 콘솔로 이동 후 왼쪽 메뉴에서 Security Groups를 선택합니다. 그리고 Create security group 버튼을 눌러서 보안 그룹 생성을 시작합니다. Security group name 은 app-was-alb-sg로 지정합니다. VPC는 처음 생성한 app-vpc를 선택합니다. app-web-service와 HTTP 통신을 위해서 80 포트를 인바운드 값으로 허용하고 Source로 app-web-sg을 선택합
- Security Group 생성: 다음으로 ECS 서비스에 적용할 보안 그룹을 생성합니다. Security group name 은 app-was-sg로 지정합니다. VPC는 처음 생성한 app-vpc를 선택합니다. 8081 포트 트래픽을 인바운드 값으로 허용하고 Source로 방금 생성한 app-was-alb-sg를 선택합니다. 구성을 완료한 다음에 Create security group 버튼을 눌러서 보안 그룹을 생성합니다.
- Security Group 생성: 기다리면 다음과 같이 두 개의 보안 그룹이 추가된 것을 확인할 수 있습니다. 보기 편하게 Name 값을 Security Group Name 과 동일하게 변경합니다.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/ai-web-application-using-amazon-ecs-and-amazon-sagemaker/blob/main/README.md
- README SHA: c75d29bdc6464d15ffacb07a4fe0274873c5cd8b
- Manifests: cdk-ai-wep-application/package.json, was/Dockerfile, was/requirements.txt, web/Dockerfile, web/package.json
- Sampled source files: was/app/main.py, web/app/app.js, cdk-ai-wep-application/lib/cdk-ai-wep-application-stack.ts, ml/src/deploy.py
- Git tree state: captured
- Evidence fingerprint: c3461cd3a0567dccae8c4c9bb2fbc05ab9edc6b850c3b3690fc7dfd1c2fad6bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
