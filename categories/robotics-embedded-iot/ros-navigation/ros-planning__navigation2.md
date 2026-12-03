---
repository: ros-navigation/navigation2
legacy_repository_slug: ros-planning/navigation2
url: https://github.com/ros-navigation/navigation2
category: robotics-embedded-iot
subcategory: ros-navigation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: Canonical repository README, LICENSE, nav2_bt_navigator/package.xml, nav2_controller/package.xml and nav2_bringup/package.xml inspected
---

# ros-navigation/navigation2

**Current canonical repository:** [https://github.com/ros-navigation/navigation2](https://github.com/ros-navigation/navigation2)  
**Original catalogue candidate:** ros-planning/navigation2  
**Category:** Robotics, embedded systems and IoT / ROS 2 mobile robot navigation stack  
**Default branch:** main  
**Audit status:** Manual static review after the repository path/organization moved. Package manifests and the root license map were inspected; no ROS 2 workspace, map, robot or navigation stack was built or launched.

## Technology stack

- **Middleware:** ROS 2 with a multi-package ament/CMake workspace.
- **Languages:** Primarily C++ with ROS 2 nodes, plugins, configuration and launch files; related packages and tools include Python.
- **Core dependencies/interfaces:** ROS 2 client libraries, lifecycle nodes, TF, geometry/nav messages, pluginlib and BehaviorTree.CPP integration.
- **Core packages:** AMCL/localization, behavior tree navigator, controllers, costmaps, planners, smoother, map server, waypoint follower, velocity smoother and docking.
- **Simulation/bringup:** Bring-up packages and configurations integrate Nav2 with ROS 2 simulation and robot stacks.
- **License:** Per-package/per-file. Root LICENSE lists LGPL-2.1-or-later, Apache-2.0 and BSD-3-Clause combinations; unmarked files default to Apache-2.0. Check each package.xml and file header.

## Core features

- Provides autonomous navigation capabilities for ROS 2 mobile robots.
- Uses global and local planners, controller plugins and layered costmaps to generate and track paths.
- Supports localization through AMCL and integrates with robot TF and sensor topics.
- Uses behavior trees to orchestrate navigation tasks and recovery behaviors.
- Includes waypoint following, route support, collision monitoring, velocity smoothing and docking packages.
- Provides configurable plugins and bring-up launch files for different robot platforms.

## Why and how it is useful

Nav2 is useful for building autonomous mobile robots that need to localize, plan paths, avoid obstacles and execute navigation tasks using ROS 2. Its plugin and behavior-tree architecture lets developers select planners, controllers and recovery behaviors for the robot and environment, rather than implementing the complete navigation stack themselves.

## Evidence and verification status

- [Canonical upstream README](https://github.com/ros-navigation/navigation2/blob/main/README.md)
- [Root LICENSE map](https://github.com/ros-navigation/navigation2/blob/main/LICENSE)
- [BT Navigator package manifest](https://github.com/ros-navigation/navigation2/blob/main/nav2_bt_navigator/package.xml)
- [Controller package manifest](https://github.com/ros-navigation/navigation2/blob/main/nav2_controller/package.xml)
- [Bringup package manifest](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/package.xml)
- [Official documentation](https://docs.nav2.org/)
- Verified: canonical repository identity, package families, ROS 2 build system and package-specific license declarations.
- **Repository transfer caveat:** The original ros-planning/navigation2 path redirects to the current ros-navigation/navigation2 organization. The dossier preserves the original path in frontmatter while using the canonical location.
- **License caveat:** The root license file explicitly lists multiple licenses. The inspected core package manifests declare Apache-2.0, but every Nav2 package/source file should be checked individually before reuse or redistribution.
- **Platform caveat:** Nav2 is tied to ROS 2 distributions and their package/dependency versions. Select a supported ROS distribution and matching Nav2 release; the main branch is development source.
- **Safety caveat:** Autonomous navigation is safety-relevant. Validate robot footprint, sensor frames, costmaps, velocity limits, stopping behavior and recovery configuration on the target platform in a controlled environment.
- Not verified: map localization quality, planner/controller behavior, obstacle avoidance, ROS distribution compatibility, multi-robot operation or physical navigation safety.
