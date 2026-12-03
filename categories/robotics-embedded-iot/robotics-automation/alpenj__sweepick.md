---
repository: alpenj/sweepick
url: https://github.com/alpenj/sweepick
category: robotics-embedded-iot
subcategory: robotics-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_source_verified
audit_date: 2026-12-04
verification_scope: README (Korean/English links), ARCHITECTURE.md and hashed MuJoCo requirements inspected; no root LICENSE found
---

# alpenj/sweepick

**GitHub:** [https://github.com/alpenj/sweepick](https://github.com/alpenj/sweepick)  
**Category:** Robotics, embedded systems and IoT / dual-arm mobile manipulation  
**Default branch:** `main`  
**Audit status:** Source-backed static review of the simulation, imitation-learning pipeline, mobile-base/arm handoff design and robot execution architecture. No MuJoCo simulation, policy training, robot connection or task run was performed.

## Technology stack

- **Robot platform:** TurtleBot3 Waffle mobile base with two SO-101 arms, RGB-D sensing and wrist cameras, according to the README.
- **Middleware/control:** ROS 2 interfaces and C++ runtime packages are described in `ARCHITECTURE.md`; Python research/policy layer is separate from the low-level control responsibility.
- **Simulation/data:** MuJoCo, RoboTwin expert demonstrations, LeRobot dataset conversion and ACT imitation learning.
- **Perception/calibration:** RGB-D and wrist RGB observations, camera-to-base transform and visual alignment.
- **Dependencies:** A hashed `requirements-mujoco.txt` is present; it was generated for Python 3.12. Separate requirement files distinguish simulation and cowork environments.
- **License:** No root LICENSE file was found in the inspected repository listing; code reuse permissions are not established by the reviewed files.

## Core features

- Implements a dual-arm mobile manipulation workflow for picking small objects from the floor and moving them to a target container.
- Includes MuJoCo simulation, expert demonstration generation, LeRobot conversion, policy training/rollout scripts and hardware integration notes.
- Uses ACT imitation learning with multi-camera observation and joint-angle action space.
- README reports 565 training views produced from 113 successful expert trajectories and describes separate simulation and real-robot evaluation.
- Defines a handoff protocol between mobile base and arms, including readiness/acknowledgement, heartbeat and limits on base movement during arm work.
- Includes architecture notes separating Python research, localization and C++ real-time control responsibilities.

## Why and how it is useful

Sweepick is useful as a reference for combining imitation learning, simulation-generated demonstrations, a dual-arm manipulator and a mobile base. It is particularly relevant for studying the data path from expert demonstrations to LeRobot datasets and policy evaluation, as well as the interfaces needed to coordinate base and arm behavior.

## Evidence and verification status

- [Upstream README](https://github.com/alpenj/sweepick/blob/main/README.md)
- [Architecture document](https://github.com/alpenj/sweepick/blob/main/ARCHITECTURE.md)
- [MuJoCo requirements](https://github.com/alpenj/sweepick/blob/main/requirements-mujoco.txt)
- [Source tree](https://github.com/alpenj/sweepick/tree/main)
- Verified: robot/platform description, simulation/data pipeline, demonstration counts, policy/task scope, heartbeat/handoff architecture and absence of a root license in the inspected inventory.
- **Status/result caveat:** README reports 27/31 (87.1%) success on a separate simulation test set and 132/143 (92.3%) over the full evaluation grid. These are project-reported results; this audit did not rerun them.
- **Important control-layer caveat:** `ARCHITECTURE.md` says the current real-robot execution path drives SO-101 servos from a Python executor and has not yet been moved to the proposed C++ real-time control layer. The document explicitly says hard real-time behavior has not been established.
- **License caveat:** No root LICENSE was found. Public source visibility does not establish permission to reuse or redistribute the code, hardware assets or datasets.
- **Physical safety caveat:** README describes a working real-robot demonstration, but does not establish a certified safety system. Review joint limits, interlocks, emergency stop, base/arm collision handling and operator supervision before physical use.
- Not verified: simulation reproducibility, policy training outcomes, real-world success rates, timing guarantees, hardware safety, collision recovery or long-term reliability.
