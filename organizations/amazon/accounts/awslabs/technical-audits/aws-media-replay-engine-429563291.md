# awslabs/aws-media-replay-engine

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-media-replay-engine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:30:20+00:00

## Project purpose

Media Replay Engine (MRE) is a framework for building automated video clipping and replay (highlight) generation pipelines using AWS services for live and video-on-demand (VOD) content. With MRE, you can focus on building the business logic around video clipping without worrying about pipeline orchestration, data movement and persistence.

## Why this project is used

Media Replay Engine (MRE) is a framework to build automated video clipping and replay (highlight) generation pipelines for live and video-on-demand content.

## Core features

- Event Data Export - Within Amazon EventBridge, enable the rule named **aws-mre-data-exporter-MREEventDataExportRule**: Event Data Export - Within Amazon EventBridge, enable the rule named **aws-mre-data-exporter-MREEventDataExportRule**
  - Evidence: README.md#Enabling Optional Data Export Features
- EDL Export - Within Amazon EventBridge, enable the rule named **aws-mre-clip-generation-MREEventEndRule**: EDL Export - Within Amazon EventBridge, enable the rule named **aws-mre-clip-generation-MREEventEndRule**
  - Evidence: README.md#Enabling Optional Data Export Features

## Technology stack

- Languages: Python, JavaScript, Shell, CSS, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/sha256-js, @aws-sdk/protocol-http, @aws-sdk/signature-v4, @babel/plugin-proposal-private-property-in-object, @emotion/react, @emotion/styled, @material-ui/core, @material-ui/icons, @material-ui/lab, @tanstack/react-query, Babel, Jinja2, MarkupSafe, PyJWT, PyYAML, Pygments, Sphinx, WebOb, WebTest, ajv, alabaster, attrs, autodoc, aws-amplify, aws-cdk-lib, aws-cdk.asset-awscli-v1, aws-cdk.asset-kubectl-v20, aws-cdk.asset-node-proxy-agent-v5, aws-cloudfront-sign, aws-lambda-powertools, beautifulsoup4, blessed, boto3, botocore, cattrs, cdk-nag, certifi, chalice, chalicedoc, charset-normalizer, click, clsx, constructs, decorator, docutils, execnet, filelock, history, idna, imagesize, importlib-resources, iniconfig, inquirer, jmespath, jsii, jsonschema, lodash, material-ui, moment, moment-duration-format, opensearch-py, packaging, pluggy, protocol-http, publication, py, pyasn1, pyrsistent, pytest, pytest-html, pytest-metadata, pytest-mock, pytest-xdist, python-dateutil, python-editor, randomcolor, react, react-datetime-picker, react-diff-viewer, react-dom, react-hls-player, react-player, react-router-dom, react-scripts, readchar, recharts, requests, requests-aws4auth, rsa, s3transfer, signature-v4, six, snowballstemmer, soupsieve, sphinxcontrib-applehelp, sphinxcontrib-devhelp, sphinxcontrib-htmlhelp, sphinxcontrib-jsmath, sphinxcontrib-qthelp, sphinxcontrib-serializinghtml, typeguard, typing_extensions, urllib3, uuid, waitress, wcwidth
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/source/mre-fan-experience-frontend/src/App.js, samples/source/mre-fan-experience-frontend/src/index.js, samples/source/mre-live-news-segmenter/ui/src/api/index.ts, samples/source/mre-live-news-segmenter/ui/src/components/BaseAccordion/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: MRE uses AWS_IAM to authorize REST API requests for both the Control and Data planes. The following screenshot shows how to test authentication to the MRE Control plane API using Postman. Be sure to specify the AccessKey and SecretKey for your own AWS environment.
- Improve HTTPS viewer connection security: The CloudFront distribution deployed by MRE allows for SSLv3 or TLSv1 for HTTPS viewer connections.
- Improve HTTPS viewer connection security: However, it is recommended that customers help protect viewer connections by specifying a viewer certificate that enforces a minimum of TLSv1.2 in the security policy. In order to enforce TLSv1.2 in the security policy, update the Cloudfront Distribution by specifying a CNAME and the location of the SSL/TLS certificate. For more information on this
- Limitations: * While MRE deploys all the relevant AWS resources to facilitate automated video clipping and replay generation pipelines, you are still responsible for managing the service limits of those AWS resources via either AWS Service Quotas or AWS Support Center.
- Limitations: * MRE currently uses a custom resource provider (based on Lambda) to work around a known AWS CDK limitation ( ) by creating the DynamoDB GSIs programmatically and polling them periodically to know when they become active. As of today, the custom resource provider in CDK has a maximum timeout limit of 2 hours and in some cases where the PluginResult
- Limitations: * Delete old and unwanted Events via the MRE Frontend or DELETE /event/{name}/program/{program} Controlplane API.
- Limitations: * Backup existing PluginResult table, purge it, rerun the MRE installer, and then restore the data from backup.

## Evidence and provenance

- README: https://github.com/awslabs/aws-media-replay-engine/blob/main/README.md
- README SHA: 016ccf52b8528b417c4be8edfd2d79a921315c6a
- Manifests: tests/requirements.txt, deployment/lambda_layer_factory/Dockerfile, docs/source/requirements.txt, source/frontend/package.json, source/gateway/requirements.txt, source/shared/requirements.txt
- Sampled source files: samples/source/mre-fan-experience-frontend/src/App.js, samples/source/mre-fan-experience-frontend/src/index.js, samples/source/mre-live-news-segmenter/ui/src/api/index.ts, samples/source/mre-live-news-segmenter/ui/src/components/BaseAccordion/index.ts
- Git tree state: captured
- Evidence fingerprint: 2db06c69bfc7a6e3f12a8061333f924108923c6c544a62c7b6ac56380c8630aa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
