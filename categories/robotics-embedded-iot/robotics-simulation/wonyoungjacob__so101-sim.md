---
repository: wonyoungjacob/so101-sim
url: https://github.com/wonyoungjacob/so101-sim
category: robotics-embedded-iot
subcategory: robotics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, MIT LICENSE, simulation/policy pipeline and test descriptions inspected
---

# wonyoungjacob/so101-sim

**GitHub:** [https://github.com/wonyoungjacob/so101-sim](https://github.com/wonyoungjacob/so101-sim)  
**Category:** Robotics, embedded systems and IoT / SO-101 imitation-learning simulation  
**Default branch:** `main`  
**Audit status:** Manual static review of the MuJoCo environment, imitation-learning pipeline, dataset-generation plan and MIT license. No expert demonstration, policy training, evaluation rollout or robot hardware test was run.

## Technology stack

- **Robot model:** SO-101 5-axis arm with gripper; README says the simulation uses the MuJoCo Menagerie SO-ARM100 MJCF as a proxy.
- **Simulation:** MuJoCo and a Gymnasium environment.
- **Observation/action:** Three cameras (two front, one wrist) plus six joint values; six absolute joint-angle actions.
- **Learning pipeline:** IK expert demonstration collection, LeRobot dataset conversion, training and rollout scripts.
- **Policies planned:** ACT, Diffusion, SmolVLA and π₀.5.
- **License:** MIT.

## Core features

- Recreates a lab SO-101 placement setup with cameras, concrete blocks and target cells in MuJoCo.
- Includes Damped Least Squares IK and expert demonstration collection with quality gates.
- Defines masonry-style placement metrics using block-corner/gauge error rather than only center-point distance.
- Provides dataset conversion, training, rollout and four-policy comparison scripts.
- Uses fixed training/evaluation seed ranges so models can be compared on non-overlapping placements.
- Includes camera calibration application scripts and wrist-camera mounting assets.

## Why and how it is useful

SO101 Sim is useful for studying sim-to-real imitation-learning workflows for precise object placement with a low-cost arm. Its task-specific geometric metrics, camera calibration and dataset pipeline are relevant to researchers who want to evaluate policy behavior against physical placement tolerances rather than a generic end-effector distance.

## Evidence and verification status

- [Upstream README](https://github.com/wonyoungjacob/so101-sim/blob/main/README.md)
- [MIT LICENSE](https://github.com/wonyoungjacob/so101-sim/blob/main/LICENSE)
- [Pipeline documentation](https://github.com/wonyoungjacob/so101-sim/tree/main/docs)
- [Source tree](https://github.com/wonyoungjacob/so101-sim/tree/main)
- Verified: task setup, model proxy, three-camera/six-joint observation, action representation, policy pipeline, evaluation protocol and MIT license.
- **Critical experiment-status caveat:** README explicitly says policy training and the four-policy comparison results are not yet available; they are planned for a GPU server. The repository does not publish completed policy performance metrics.
- **Model fidelity caveat:** The SO-ARM100 MJCF is used as a proxy for SO-101. Physical joint calibration, camera calibration, gripper behavior and actuator matching require separate validation.
- Not verified: environment execution, expert trajectories, LeRobot conversion, model training, policy results, physical placement accuracy or sim-to-real transfer.
