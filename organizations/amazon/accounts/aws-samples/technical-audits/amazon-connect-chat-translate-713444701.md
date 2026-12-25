# aws-samples/amazon-connect-chat-translate

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-chat-translate
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:08:36+00:00

## Project purpose

**NOTE: This is a fork of VoiceFoundry's GitHub repository that addresses deployment issues reported by users and provides ability to address any future user concerns.**

## Why this project is used

AWS Amplify project to demonstrate Amazon Connect Chat with realtime language detection and translation

## Core features

- The web app looks for a contact attribute of x_lang if set then the language will be set accordingly. (Supported languages for translation: https://docs.aws.ama: The web app looks for a contact attribute of x_lang if set then the language will be set accordingly. (Supported languages for translation: https://docs.aws.amazon.com/translate/latest/dg/what-is.html)
  - Evidence: README.md#Features
- If no x_lang contact attribute is set, the FIRST message from the customer will be used to perform language detection using Amazon Comprehend. (Supported langua: If no x_lang contact attribute is set, the FIRST message from the customer will be used to perform language detection using Amazon Comprehend. (Supported languages for detection: https://docs.aws.amazon.com/comprehend/latest/dg/how-languages.html)
  - Evidence: README.md#Features
- Agent side is hardcoded to 'en': Agent side is hardcoded to 'en'
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/auth, @aws-amplify/core, @aws-amplify/predictions, @aws-amplify/storage, @aws-amplify/ui-react, @babel/core, @babel/plugin-proposal-private-property-in-object, @babel/plugin-syntax-flow, @babel/plugin-transform-react-jsx, @craco/craco, @semantic-ui-react/craco-less, @svgr/webpack, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, amazon-connect-chatjs, amazon-connect-streams, aws-amplify, aws-cdk-lib, aws-sdk, constructs, craco-less, dompurify, json5, nth-check, postcss, postinstallscript, react, react-dom, react-hooks-global-state, react-router-dom, react-scripts, semantic-ui-less, semantic-ui-react, typescript, web-vitals, webpack
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amplify/backend/function/amazonTranslateLambda/src/index.js, amplify/backend/function/postInstallScript/src/index.js, src/App.js, src/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-chat-translate/blob/main/README.md
- README SHA: 85afee4453c1193da69bbbc4b33fed32a7ffac3f
- Manifests: package.json, amplify/backend/function/amazonTranslateLambda/src/package.json, amplify/backend/function/postInstallScript/src/package.json
- Sampled source files: amplify/backend/function/amazonTranslateLambda/src/index.js, amplify/backend/function/postInstallScript/src/index.js, src/App.js, src/index.js
- Git tree state: captured
- Evidence fingerprint: 71915fba483bcaf72b95d7ab679bf25d36bfc295953cd76ea4524ff6c02ef365

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
