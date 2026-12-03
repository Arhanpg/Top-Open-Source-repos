---
repository: salikshah/wall-painter-robot
url: https://github.com/salikshah/wall-painter-robot
category: robotics-embedded-iot
subcategory: robotic-art
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, LICENSE, simulation assets and documented acceptance-test structure inspected
---

# salikshah/wall-painter-robot

**GitHub:** [https://github.com/salikshah/wall-painter-robot](https://github.com/salikshah/wall-painter-robot)  
**Category:** Robotics, embedded systems and IoT / wall-finishing robot proof of concept  
**Default branch:** main  
**Audit status:** Manual static review of the project README, simulation/robot software layout and Apache-2.0 license. No simulation was run and no physical robot was built or tested.

## Technology stack

- **Simulation:** MuJoCo physics simulation with a documented repeatable wall-contact setup.
- **Control:** Python control stack with a 50 Hz force loop for maintaining a nominal 5 N sanding-pad contact force.
- **Robot hardware path:** Small arm on a vertical rail, with real-arm code for Feetech STS3215 servos described by the README.
- **Testing/evidence:** Simulation acceptance tests, comparison against a fixed-depth controller and a documented 1080p demonstration film.
- **License:** Apache-2.0.

## Core features

- Demonstrates a small arm sweeping a sanding pad across a drywall test wall while regulating contact force.
- Simulation includes wall imperfections: a 4 mm recessed seam, 1.5-degree board lean and 2.5 mm protruding screw head.
- Compares force-feedback control with a fixed-depth baseline under the same simulated wall and pass plan.
- Provides the simulation setup, real-arm control path, acceptance-test materials and handoff/roadmap documents.
- Describes extension of the same motion/control concept to rollers, sprayers and corner tools.

## Why and how it is useful

WallFin is useful as a robotics research example for force-controlled surface finishing. It illustrates how contact feedback can help a manipulator follow imperfect surfaces, and it provides a documented simulation and hardware-integration path that other teams can study or adapt.

## Evidence and verification status

- [Upstream README](https://github.com/salikshah/wall-painter-robot/blob/main/README.md)
- [LICENSE](https://github.com/salikshah/wall-painter-robot/blob/main/LICENSE)
- [Handoff document](https://github.com/salikshah/wall-painter-robot/blob/main/HANDOFF.md)
- [Simulation directory](https://github.com/salikshah/wall-painter-robot/tree/main/sim)
- Verified: stated target task, force-loop frequency/target force, simulated wall disturbances, demo/acceptance-test scope and Apache-2.0 license.
- **Critical project-status caveat:** The README says the project was paused on 19 October 2026 and is a proof of concept. It describes the simulation as complete/reproducible and the real-arm code as dry-rehearsed; it does not claim a completed physical prototype or field deployment.
- **Safety caveat:** Real sanding creates dust and involves contact forces and moving machinery. Dust extraction, calibration, collision/force limits, emergency stopping and supervised physical testing remain important before any hardware use.
- **Results caveat:** Any simulation success numbers in the README are maintainer-reported results, not independently reproduced measurements in this audit.
- Not verified: simulation repeatability, force-control accuracy, real-arm performance, sanding quality, dust controls, hardware safety or field suitability.
