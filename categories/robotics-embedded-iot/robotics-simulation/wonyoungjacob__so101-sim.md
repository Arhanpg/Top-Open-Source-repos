---
repository: wonyoungjacob/so101-sim
url: https://github.com/wonyoungjacob/so101-sim
category: robotics-embedded-iot
subcategory: robotics-simulation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, requirements-dev.txt, requirements-win.txt, requirements-server.txt, pytest.ini and MIT LICENSE inspected
---

# wonyoungjacob/so101-sim

**GitHub:** [https://github.com/wonyoungjacob/so101-sim](https://github.com/wonyoungjacob/so101-sim)  
**Category:** Robotics, embedded systems and IoT / SO-101 imitation-learning simulation  
**Default branch:** main  
**Audit status:** Manual static review of the MuJoCo/Gymnasium environment, data-collection and policy-training workflow, dependency files and license. No dataset collection, policy training or evaluation was run.

## Technology stack

- **Robot model:** SO-101 five-axis arm with gripper; README says the simulation uses the SO-ARM100 model from MuJoCo Menagerie as a proxy.
- **Simulation:** MuJoCo 3.4.0 and Gymnasium 1.0+.
- **Numerical/image stack:** NumPy 2.0+ and Pillow 10.0+ in the Windows environment requirements.
- **Learning/data:** LeRobot dataset conversion and training/rollout scripts; README describes ACT, Diffusion, SmolVLA and π0.5 policy paths.
- **Testing:** pytest-based tests for scene setup, IK and task-specific masonry placement metrics.
- **License:** MIT.

## Core features

- Reconstructs a laboratory SO-101 placement task in a MuJoCo environment with three cameras and two concrete blocks.
- Collects inverse-kinematics expert demonstrations and converts them to a LeRobot dataset.
- Provides scripts for policy training, rollouts and comparison across four imitation-learning policies.
- Defines placement accuracy using block-face/corner geometry rather than only center-point distance.
- Uses camera observations and joint state as policy inputs, with joint-angle actions aligned to the physical servo command space.
- Separates Windows data collection/simulation requirements from the GPU-server training requirements.

## Why and how it is useful

SO101-Sim is useful as a reproducible research environment for studying imitation learning and sim-to-real transfer on a small, low-cost manipulator. It offers a task-specific benchmark, demonstration-generation pipeline and a consistent evaluation setup for comparing several policy families.

## Evidence and verification status

- [Upstream README](https://github.com/wonyoungjacob/so101-sim/blob/main/README.md)
- [Windows requirements](https://github.com/wonyoungjacob/so101-sim/blob/main/requirements-win.txt)
- [Server requirements](https://github.com/wonyoungjacob/so101-sim/blob/main/requirements-server.txt)
- [Development requirements](https://github.com/wonyoungjacob/so101-sim/blob/main/requirements-dev.txt)
- [pytest configuration](https://github.com/wonyoungjacob/so101-sim/blob/main/pytest.ini)
- [LICENSE](https://github.com/wonyoungjacob/so101-sim/blob/main/LICENSE)
- Verified: task definition, model proxy, MuJoCo/Gymnasium/NumPy requirements, four policy paths, test layout and MIT license.
- **Critical results caveat:** The README explicitly says the four policy training/comparison results are not yet available and are planned for a GPU server. Do not present the repository as having completed policy benchmarking.
- **Model caveat:** The simulation uses the SO-ARM100 MJCF as a proxy for SO-101. Differences between the simulated model and the physical setup can influence measured placement performance.
- **Evaluation caveat:** The README defines held-out seeds and custom tolerance metrics, but the training/evaluation claims were not independently reproduced in this audit.
- Not verified: environment tests, expert demonstration quality, policy training, sim-to-real performance, metric validity or robot deployment.
