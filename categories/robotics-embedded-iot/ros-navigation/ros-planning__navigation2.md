---
repository: ros-navigation/navigation2
legacy_repository_slug: ros-planning/navigation2
url: https://github.com/ros-navigation/navigation2
category: robotics-embedded-iot
subcategory: ros-navigation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: Canonical repository README, package.xml for nav2_bringup, root LICENSE and package/module inventory inspected
---

# ros-navigation/navigation2

**Current canonical repository:** [https://github.com/ros-navigation/navigation2](https://github.com/ros-navigation/navigation2)  
**Original catalogue candidate:** `ros-planning/navigation2`  
**Category:** Robotics, embedded systems and IoT / ROS 2 navigation stack  
**Default branch:** `main`  
**Audit status:** Manual static review of the current ROS Navigation 2 repository, package layout and package-specific licensing. No ROS workspace was built and no robot navigation stack was launched.

## Technology stack

- **Middleware:** ROS 2 with ament/colcon package structure.
- **Languages/build:** C++ and Python ROS packages; package metadata declares `ament_cmake` and ROS package dependencies.
- **Architecture:** Multiple composable packages including bringup, behavior-tree navigator, controller, planner, costmap, map server, lifecycle manager, velocity smoother, waypoint follower, docking and RViz plugins.
- **Plugin model:** Navigation behaviors, controllers, planners and other capabilities are extensible through ROS 2 plugin interfaces, with tutorials and API documentation linked from the README.
- **Distribution:** ROS distribution support and source/binary build status are documented on the project site.
- **License:** Mixed package-level licensing: Apache-2.0, LGPL-2.1-or-later, BSD-3-Clause and combinations. The root LICENSE says unmarked files default to Apache-2.0 and directs users to each package.xml for its exact license.

## Core features

- Provides the ROS 2 navigation system for autonomous mobile robots.
- Organizes mapping/localization inputs, costmaps, path planning, motion control, behavior trees, recovery behaviors and lifecycle-managed bringup across dedicated packages.
- Includes multiple controller/planner packages, waypoint following, velocity smoothing, collision monitoring and docking functionality in the source tree.
- Provides tutorials, configuration guides, plugin references, migration guides, API documentation and Docker/build instructions through its README.
- Supports multiple ROS distributions, with current source/binary build status linked from the README.

## Why and how it is useful

Nav2 is useful for building autonomous mobile robots that need reusable ROS 2 navigation infrastructure. It provides a modular stack for turning maps, localization and goal requests into paths and controller commands, while allowing teams to select or implement planner/controller/behavior plugins for their robot and environment.

## Evidence and verification status

- [Canonical upstream README](https://github.com/ros-navigation/navigation2/blob/main/README.md)
- [Root license map](https://github.com/ros-navigation/navigation2/blob/main/LICENSE)
- [nav2_bringup package metadata](https://github.com/ros-navigation/navigation2/blob/main/nav2_bringup/package.xml)
- [Navigation 2 documentation](https://docs.nav2.org/)
- Verified: current canonical organization, package/module inventory, ROS 2 build metadata, build/docs entry points and package-level license scheme.
- **Repository identity caveat:** The original `ros-planning/navigation2` address now redirects to the canonical `ros-navigation/navigation2` repository. The dossier keeps the legacy slug for Batch 1 traceability.
- **License caveat:** Do not assume every package uses Apache-2.0. Review the package.xml for the exact Nav2 package being copied or redistributed.
- **Robot-safety caveat:** Navigation output is not by itself a complete functional-safety system. Validate stopping distances, sensor-failure handling, costmap behavior, controller limits, emergency-stop paths and hardware interlocks for the target robot.
- Not verified: build, ROS distribution compatibility, robot-specific tuning, navigation success rate, obstacle avoidance, dynamic environments, docking accuracy or production safety.
