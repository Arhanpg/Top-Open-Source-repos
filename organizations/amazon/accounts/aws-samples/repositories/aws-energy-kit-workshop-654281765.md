# aws-samples/aws-energy-kit-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-energy-kit-workshop](https://github.com/aws-samples/aws-energy-kit-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-energy-kit-workshop/blob/main/README.md)
- README blob SHA: 34687eb350f2c8656162917dbf84385d8a0b1c12
- README bytes captured: 24333
- README truncated at capture limit: False
- Repository ID: 654281765
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T14:57:37+00:00

### Short excerpt (up to 300 words)

> npm ci npm ci You can test your

### README headings

- EnergyKit Toolbox Demo and Workshop CDK Application
- 🛠 What you will build
- 💲 Cost and Licenses
- Application Stacks
- Shared Resource Stack
- IoT Stack
- Simulator Stack
- Web Stack
- 🚀 How to Deploy
- 🎒 Pre-requisites
- 🚀 Setup
- 0/ Use git to clone this repository to your local environment
- 1/ Set up your AWS environment
- 2/ Prepare your CDK environment
- --Context Parameters--
- 3/ Install dependencies, Bootstrap CDK, build, and synthesize the CDK app
- a/ Install dependencies
- b/ Bootstrap CDK
- c/ Build your node application and environment
- d/ Synthesize the CDK application
- 4/ Create a secret to store the password for the Wifi network used by your devices
- a/ To create a new secret:
- b/ To update an existing secret:
- 6/ Deploy the application
- 7/ Optional: Set up the Amplify Web Application
- 🛠 Usage
- 1/ Make sure all the infrastructure deployed properly
- 2/ Utilize the EnergyKit Simulator Node-Red Instances
- 3/ Provision your Greengrass Core Device with the Greengrass Vending Machine
- 4/ Provision your EnergyKit Embedded Greengrass Client Devices with IoT Vending Machine

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: a/ Install dependencies

> npm ci

### Technology and requirements: a/ Install dependencies

> npm ci

### Limitations and security: Static development security test

> You can test your

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 507,335 |
| Python | 140,223 |
| Shell | 57,458 |
| JavaScript | 31,639 |
| HTML | 364 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-amplify-alpha, @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-authorizers-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-cdk/aws-appsync-alpha, @aws-cdk/aws-cognito-identitypool-alpha, @aws-cdk/aws-iot-actions-alpha, @aws-cdk/aws-iot-alpha, @aws-cdk/aws-iotevents-alpha, @aws-cdk/aws-kinesisfirehose-alpha, @aws-sdk/client-greengrassv2, @aws-sdk/client-iot, @aws-sdk/client-ssm, @aws-solutions-constructs/aws-cloudfront-s3, @aws-solutions-constructs/aws-lambda-stepfunctions, @types/aws-lambda, @types/jest, @types/js-yaml, @types/lodash, @types/node
- lib/constructs/construct-timestream-reader/layer/requirements.txt (capture: captured) — dependency clues: numpy, sqlparse
- lib/constructs/construct-iot-vending-machine/rpi-image-builder-thing/aws-iot-fleet-provisioning/requirements.txt (capture: captured) — dependency clues: asyncio, awsiotsdk, pyfiglet
- lib/constructs/construct-iot-vending-machine/rpi-image-builder-thing/energykit-embedded/requirements.txt (capture: captured) — dependency clues: Adafruit-BME280, Adafruit-Blinka, Adafruit-GPIO, Adafruit-PlatformDetect, Adafruit-PureIO, Pillow, RPi.GPIO, adafruit-circuitpython-bme280, adafruit-circuitpython-busdevice, adafruit-circuitpython-lis3dh, adafruit-circuitpython-requests, adafruit-circuitpython-typing, adafruit-python-shell, args, asyncio, awscrt, awsiotsdk, certifi, chardet, clint
- lib/stacks/stack-web/app/energy-kit-web/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-iot, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, eslint, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-react-refresh, react, react-dom, react-hot-toast, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 4
- Last updated: 2026-05-27T14:40:08Z
- Last pushed: 2024-03-26T17:19:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-energy-kit-workshop)
- [README](https://github.com/aws-samples/aws-energy-kit-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-energy-kit-workshop/issues)
- [Releases](https://github.com/aws-samples/aws-energy-kit-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
