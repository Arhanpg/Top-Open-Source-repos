# google/bookbot-navigation

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bookbot-navigation
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:17:54+00:00

## Project purpose

This collection of ROS packages represents a simple motion planning stack for a library book delivery robot. This planning stack consists of three primary planning nodes: 1. primitive_planner is a path planner that performs an A* search through a tree of motion primitives. 2. primitive_velocity_planner is a velocity profile planner that plans an optimal velocity profile for a specified path. This node also performs an A* search through a tree of velocity profile primitives. 3. trajectory_following_controller is a simple trajectory following controller that uses pure pursuit to compute control commands that keep the robot following its planned trajectory.

## Why this project is used

This collection of ROS packages represents a simple motion planning stack for a library book delivery robot. This planning stack consists of three primary planning nodes: 1. primitive_planner is a path planner that performs an A* search through a tree of motion primitives. 2. primitive_velocity_planner is a velocity profile planner that plans an optimal velocity profile for a specified path. This node also performs an A* search through a tree of velocity profile primitives. 3. trajectory_following_controller is a simple trajectory following controller that uses pure pursuit to compute control commands that keep the robot following its planned trajectory.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bookbot_base_simulator/src/bookbot_base_simulator.cpp, bookbot_base_simulator/src/bookbot_base_simulator_node.cpp, bookbot_base_simulator/src/robot_motion_model.cpp, path_converter/src/path_converter_node.cpp

## Setup and usage

- Basic Usage: To try out the bookbot navigation planner:
- Basic Usage: 1. Compile the packages in a ROS workspace (and resource the setup.bash for the workspace to ensure rviz can find the waypoint tool)
- Basic Usage: 2. Load the primitive_velocity_planner/rviz/planner.rviz config in rviz
- Basic Usage: 3. Run the planning stack in simulation with a static example obstacle grid:
- Basic Usage: roslaunch primitive_velocity_planner test_primitive_velocity_planner.launch
- Basic Usage: 4. Set new waypoints by clicking on the waypoint tool (or using w as a hotkey) and then shift-click to append a new waypoint or ctrl-click to replace the existing set of waypoints.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bookbot-navigation/blob/master/README.md
- README SHA: 43a4bd1ae4c26baf371d0bd3780dcedf425909e5
- Manifests: bookbot_base_simulator/CMakeLists.txt, path_converter/CMakeLists.txt, planning_msgs/CMakeLists.txt, primitive_planner/CMakeLists.txt, primitive_velocity_planner/CMakeLists.txt, ros_utilities/CMakeLists.txt
- Sampled source files: bookbot_base_simulator/src/bookbot_base_simulator.cpp, bookbot_base_simulator/src/bookbot_base_simulator_node.cpp, bookbot_base_simulator/src/robot_motion_model.cpp, path_converter/src/path_converter_node.cpp
- Git tree state: captured
- Evidence fingerprint: 496e85023b6848fe9d22eb1f6fc0f297447323a82ee4251f8971587baf9170e1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
