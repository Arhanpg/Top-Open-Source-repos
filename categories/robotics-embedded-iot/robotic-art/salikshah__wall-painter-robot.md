---
repository: salikshah/wall-painter-robot
url: https://github.com/salikshah/wall-painter-robot
category: robotics-embedded-iot
subcategory: robotic-art
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, CITATION.cff, LICENSE and simulation/force-control project description inspected
---

# salikshah/wall-painter-robot

**GitHub:** [https://github.com/salikshah/wall-painter-robot](https://github.com/salikshah/wall-painter-robot)  
**Category:** Robotics, embedded systems and IoT / wall-finishing and force-control robot  
**Default branch:** `main`  
**Audit status:** Manual static review of the WallFin proof-of-concept, citation metadata, simulation results and Apache-2.0 license. No MuJoCo run, physical-arm test or acceptance test was executed.

## Technology stack

- **Project:** WallFin simulation-first wall-sanding/finishing robot.
- **Simulation:** MuJoCo model of a small arm mounted on a vertical rail with a test wall containing a seam, tilt and protruding screw head.
- **Control:** README describes a force-control loop targeting 5 N contact force, with a 50 Hz control loop.
- **Hardware path:** SO-101-style arm; real-arm code is described as a dry-rehearsed implementation for Feetech STS3215 servos.
- **Evaluation:** Simulation acceptance tests, repeatable run configuration and 1080p demonstration video are included according to the README/CITATION metadata.
- **License:** Apache-2.0.

## Core features

- Simulates wall sanding/finishing with an arm mounted on a vertical rail.
- Uses force feedback to maintain a target contact force while following uneven wall geometry.
- Includes a comparison against a fixed-depth controller.
- README reports simulation metrics for contact duty, wall coverage and force error.
- Includes simulation assets, force controller, acceptance tests, demo video and a handoff document.
- Provides a described path for extending the same robotic concept to painting, spraying and corner tools.

## Why and how it is useful

WallFin is useful as a research proof of concept for force-controlled contact tasks on large surfaces. It can be studied for simulating tool contact, comparing force-feedback against fixed-position behavior and structuring acceptance tests around uneven work surfaces. It is not presented by its maintainer as a finished commercial robot.

## Evidence and verification status

- [Upstream README](https://github.com/salikshah/wall-painter-robot/blob/main/README.md)
- [CITATION.cff](https://github.com/salikshah/wall-painter-robot/blob/main/CITATION.cff)
- [LICENSE](https://github.com/salikshah/wall-painter-robot/blob/main/LICENSE)
- [Handoff / project state](https://github.com/salikshah/wall-painter-robot/blob/main/HANDOFF.md)
- Verified: simulation-first project purpose, 5 N target, 50 Hz force-loop description, Apache-2.0 declaration and release date 19 October 2026.
- **Project status:** README says the work is paused as of 19 October 2026 and identifies it as a proof of concept. It describes the simulation as complete/reproducible and the real-arm code as dry-rehearsed; it does not claim a completed physical prototype.
- **Metric caveat:** The README reports 97.8% wall contact duty and 100% wall coverage for the force loop in simulation. These are project-reported results; this audit did not reproduce the run or independently validate the metrics.
- **Physical safety caveat:** A 5 N simulated target does not establish safe contact on real drywall, hidden wiring, fixtures or occupants. Physical deployment would require force limits, collision protection, dust extraction, calibration and supervised trials.
- Not verified: simulation reproduction, real-arm execution, force sensor calibration, sanding quality, dust extraction, safety, reliability or field performance.
