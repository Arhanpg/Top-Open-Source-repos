# aws-samples/aiml-driving-behaviour-cloning-using-cnn

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/aiml-driving-behaviour-cloning-using-cnn
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:36:21+00:00

## Project purpose

Training and Driving a simulator vehicle using Image data and Convolution Neural Network.

## Why this project is used

Training and Driving a simulator vehicle using Image data and Convolution Neural Network.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: carla-manual-2.py, carla-manual-datacollect.py, cnn_control.py

## Setup and usage

- Getting started: Building self-driving models could require a lot of steps starting from gathering data (images, video streams, multiple sensor data from Camera
- Getting started: and other sensors etc). This data collection from real world physical sources could take up a lot of time and effort.
- Getting started: This could also increase the time taken for testing different versions of the model.
- Getting started: In this sample, we build a simple Convolution Neural Network to only train on Image data and steering input from manual driving. After training this model can be tested by real time inferencing on the simulator with other tracks, parameters, etc.
- Getting started: We also close the loop by letting this model inference on the simulator directly, so that we can see the model driving the car.
- Getting started: This sample just shows the basic flow of doing this closed loop simulation pattern and lets the builders focus of whatever AWS services can be used to scale this. For eg: this sample runs on an EC2 with GPU to do all the data collection, training the model and inferencing on the simulator. In production or scaled up mode, this can be delegated to r

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/aiml-driving-behaviour-cloning-using-cnn/blob/main/README.md
- README SHA: 18e817d94bec3d0f82452f758030bf9c1dafc435
- Manifests: none
- Sampled source files: carla-manual-2.py, carla-manual-datacollect.py, cnn_control.py
- Git tree state: captured
- Evidence fingerprint: 5f4b8abe5e36c9cae09f3cf14f0be77ee114ea3d9424d574aec2dd1777d577e1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
