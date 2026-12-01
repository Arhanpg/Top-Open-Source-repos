# aws-samples/aws-healthimaging-samples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-healthimaging-samples](https://github.com/aws-samples/aws-healthimaging-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-healthimaging-samples/blob/main/README.md)
- README blob SHA: 8a695274bb2dbffc1f246a141faa00457d16c44e
- README bytes captured: 7323
- README truncated at capture limit: False
- Repository ID: 583087189
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample projects on working with AWS HealthImaging, an AWS service that allows you to store, analyze, and share medical images in the cloud at petabyte scale.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T16:44:03+00:00

### Short excerpt (up to 300 words)

> This AWS CDK project See CONTRIBUTING for more

### README headings

- AWS HealthImaging Samples
- Ingestion
- [S3 StoreSCP](s3-storescp) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- [DICOM Ingestion From On-Prem to AWS HealthImaging](dicom-ingestion-to-s3-healthimaging/) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- [AWS HealthImaging Metadata Index with RDBMS and Datalake (Athena)](metadata-index/) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- Validate/Verify
- [Pixel Data Verification](pixel-data-verification/) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
- Retrieval
- [AHI Batch Image Frame Retrieval](ahi-batch-image-frame-retrieve/) ![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=for-the-badge&logo=c%2B%2B&logoColor=white)
- Proxies
- [DIMSE to AHI Proxy](DIMSEAHIProxy/) ![Python](https://img.shields.io/badge/Python-python?style=for-the-badge&logo=python&logoColor=white)
- [DICOMWeb QIDO/WADO-RS Proxy](dicomweb-proxy/) ![Python](https://img.shields.io/badge/Python-python?style=for-the-badge&logo=python&logoColor=white)
- [Tile Level Marker (TLM) Proxy](tile-level-marker-proxy/) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- [Amazon CloudFront Delivery](amazon-cloudfront-delivery/) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- Front-End
- [OHIF Viewer integrated to AWS HealthImaging via OIDC](AHI-OIDC-OHIF-installer/) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)
- [AWS HealthImaging Viewer UI](imaging-viewer-ui/) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB) ![Amplify](https://img.shields.io/badge/Amplify-ff9900?style=for-the-badge&logo=awsamplify&logoColor=FFFFFF)
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: [OHIF Viewer integrated to AWS HealthImaging via OIDC](AHI-OIDC-OHIF-installer/) ![CDK](https://img.shields.io/badge/cdk-ff9900?style=for-the-badge)

> This AWS CDK project

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 425,889 |
| JavaScript | 323,936 |
| C++ | 103,335 |
| TypeScript | 79,291 |
| CMake | 6,087 |
| Dockerfile | 2,585 |
| Shell | 2,287 |
| Batchfile | 874 |
| HTML | 491 |
| CSS | 120 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- ahi-batch-image-frame-retrieve/CMakeLists.txt (capture: captured)
- amazon-cloudfront-delivery/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- dicom-ingestion-to-s3-healthimaging/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-codestar-alpha, aws-cdk.aws-lambda-python-alpha, boto3, botocore, colorama, constructs
- dicomweb-proxy/Dockerfile (capture: captured)
- dicomweb-proxy/requirements.txt (capture: captured) — dependency clues: Flask, boto3, botocore, flask-cors, highdicom, mysql-connector-python, orjson, pillow, pydicom, pylibjpeg-openjpeg, redis, requests-toolbelt, waitress
- DIMSEAHIProxy/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pydicom, pynetdicom, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 78
- Forks at capture: 132
- Last updated: 2026-08-18T19:03:10Z
- Last pushed: 2026-04-27T18:58:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-healthimaging-samples)
- [README](https://github.com/aws-samples/aws-healthimaging-samples/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-healthimaging-samples/issues)
- [Releases](https://github.com/aws-samples/aws-healthimaging-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
