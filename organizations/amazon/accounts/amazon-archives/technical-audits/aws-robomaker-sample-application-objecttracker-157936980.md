# amazon-archives/aws-robomaker-sample-application-objecttracker

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-robomaker-sample-application-objecttracker
- Default branch: ros1
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T09:27:29+00:00

## Project purpose

This Sample Application can train a reinforcement learning model to make a TurtleBot WafflePi to follow a TurtleBot burger. It can then deploy and run the learned model to a real-life TurtleBot WafflePi via AWS RoboMaker.

## Why this project is used

Use AWS RoboMaker and demonstrate a simulation that can train a reinforcement learning model to make a TurtleBot WafflePi to follow a TurtleBot burger, and then Deploy via RoboMaker to the robot.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, CMake, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: robot_ws/src/object_tracker_robot/scripts/download_model.py, robot_ws/src/object_tracker_robot/scripts/run_turtlebot_controller.sh, robot_ws/src/turtlebot_controller/__init__.py, robot_ws/src/turtlebot_controller/robomaker/__init__.py

## Setup and usage

- Usage (without RoboMaker): If you plan on using this application with AWS RoboMaker, you can find more detailed instructions in the "Usage with RoboMaker" section.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-robomaker-sample-application-objecttracker/blob/ros1/README.md
- README SHA: 215ceda808fe7067a8d3f06a7eea43165b7d2e72
- Manifests: Makefile, robot_ws/src/object_tracker_robot/CMakeLists.txt, robot_ws/src/turtlebot_controller/setup.py, simulation_ws/src/object_tracker_simulation/CMakeLists.txt, simulation_ws/src/sagemaker_rl_agent/setup.py, simulation_ws/src/turtlebot3_description_reduced_mesh/CMakeLists.txt
- Sampled source files: robot_ws/src/object_tracker_robot/scripts/download_model.py, robot_ws/src/object_tracker_robot/scripts/run_turtlebot_controller.sh
- Git tree state: captured
- Evidence fingerprint: c8655af8925b3b095111b4617a25a362e528c0d89eb778e24fd91523116b458f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
