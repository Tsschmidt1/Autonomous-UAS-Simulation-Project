# GPS-Denied Autonomous Flight Stack

A simulation-validated autonomy stack for flying mapped 3D
obstacle-avoidance missions with no external position source. The
configuration is **GPS-denied: vision + IMU + baro** (stock indoor sensor
set): an ORB-SLAM3 visual-inertial pose is gated and fused into PX4's EKF2
as an external-vision measurement, a 3D occupancy map is built from the
depth camera, and a three-stage planner flies the drone over and around
obstacles on the fused estimate. Every result is scored against simulator
ground truth, with pass bars committed to git before the flight. The stack
is validated in simulation; hardware transfer is the next step and has not
happened yet.

![Drone flying over the cube obstacle on GPS-denied vision + IMU + baro, with the estimate-versus-truth error margin overlaid](assets/gps-denied-over.png)

## What is verified

- **GPS-denied flight, bars committed before the flight:** true obstacle
  clearance 0.798 m (bar 0.25 m), true goal error 0.093 m (bar 0.75 m),
  estimate-versus-truth ATE RMSE 0.212 m over the mission window.
- **The planner generalizes:** 14 scenarios with the expected maneuver
  class declared and committed before any run; 13 of 14 matched (over,
  around, through, under, compound), true clearance ≥ 0.64 m everywhere.
- **Routing is cost-driven with margin:** the graded cost field holds
  every planned corridor to at least roughly 0.9 m of clearance, and the
  repair stage has fired 0 times on real planner output across every plan
  ever flown.
- **The sim-to-real gap is enumerated, item by item,** with the verified
  status of each safety defense stated exactly and nothing upgraded past
  its evidence: [docs/limitations.md](docs/limitations.md).

## Architecture at a glance

The stack is built around four fixed interfaces: a sensor-agnostic point
cloud into the occupancy map, a three-method map query under the planner,
a single planned-trajectory stream out to the flight executor, and one
author for the drone's pose transform. Modules on either side of each
interface can be replaced without the change rippling across it: swapping
the depth sensor is a topic remap into one adapter node, and a different
airframe is a new set of platform-limit parameters. The full design and
the reasoning behind it are in [docs/architecture.md](docs/architecture.md).

![Architecture diagram: sensor, map, planner, and flight layers connected through the four fixed seams](assets/drone-architecture-diagram.png)

## The docs

- [docs/architecture.md](docs/architecture.md): how the stack is put
  together, the four seams, the planner pipeline, and the two-stream rule
  that keeps SLAM corrections out of the flight estimator.
- [docs/verification.md](docs/verification.md): what was claimed, how it
  was tested, and the ground-truth-scored results, each against a bar that
  predates the test.
- [docs/limitations.md](docs/limitations.md): what simulation has not
  proven, stated precisely, and where hardware work closes each gap.
- [docs/troubleshooting.md](docs/troubleshooting.md): real failures found
  and fixed, including a hole discovered in the project's own defense code
  and a conclusion overturned by its own logs.

## Platform notes

The sensor set is a forward-facing depth camera with an IMU (RealSense
D435i class in sim), plus the flight controller's IMU and barometer. SLAM
ran on a desktop RTX 3080 in simulation; whether it fits a companion
computer on an airframe is an open question, characterized in
[docs/limitations.md](docs/limitations.md).

## Status and next step

All results above are simulation results. The remaining risks are
sensor-realism, compute-realism, and operating-envelope questions that
simulation structurally cannot answer, plus one named safety prerequisite
(a single, forced, verified defense-trip response) that gates indoor
flight testing. [docs/limitations.md](docs/limitations.md) maps each item
to what a hardware platform provides; that mapping is the natural starting
point for a hardware collaboration.
