# Architecture

**Summary:** Four fixed interfaces (a generic point-cloud seam into the
map, the MapQuery abstraction under the planner, the planned-trajectory
stream out, and a single author for the pose transform) keep the
perception, mapping, planning, and fusion logic independent of any
specific drone or sensor. A three-stage planner (search, B-spline,
check-and-fix) plans over the 3D map through those seams, and GPS-denied
localization fuses a gated ORB-SLAM3 pose into PX4's EKF2 under a
two-stream rule that keeps SLAM's correction jumps out of the flight loop.

This document explains how the stack is put together and why, for a
robotics team deciding whether the design is sound enough to trust on real
hardware. Every figure quoted here comes from the running configuration.
Flight-test results and accuracy numbers live in
[verification.md](verification.md); the verified status of each safety
defense is stated precisely in [limitations.md](limitations.md).

![Architecture diagram: sensor, map, planner, and flight layers connected through the four fixed seams](../assets/drone-architecture-diagram.png)

---

## Two goals, one system

The stack pursues two goals that look separate but are deliberately the same
system.

The first is a platform-agnostic training apparatus: a full simulated flight
stack (PX4 flight firmware, EKF2 state estimation, Gazebo physics, a
simulated depth camera and IMU) in which perception and control can be
exercised, instrumented, and failed safely, thousands of times, before any
motor spins on real hardware. The airframe and the sensor suite are
intentionally left as choices rather than assumptions.

The second is real GPS-denied autonomy: a drone that localizes, maps, and
plans its way through an environment using onboard vision, inertial, and
barometric sensing, with no external positioning.

The two are coupled on purpose, and the coupling is the central design bet.
The stack is organized so that the code proven in simulation can transfer to
the aircraft unchanged, and so that changing the aircraft or the sensor is a
configuration change rather than a rewrite. That transfer is design intent:
hardware validation is a later phase, and nothing here should be read as a
demonstrated sim-to-real result. A different depth
sensor is a topic remap into one adapter node. A different airframe is a new
set of platform limits fed to the planner and estimator as parameters. The
perception, mapping, planning, and fusion logic in between does not know
which drone it is flying. Four fixed interfaces, described next, enforce
that property; every other part of the system is required to talk through
them.

---

## The seams

A seam here is an interface that is treated as non-negotiable: modules on
either side may be rewritten or replaced, but the interface itself is held
fixed, so a change on one side cannot ripple to the other. Four of them
carry the whole architecture.

**The sensor-agnostic point cloud (`/points_map_input`).** Exactly one node,
`pointcloud_frame_relay`, knows anything about the specific depth sensor. It
subscribes to the raw sensor topic, corrects that sensor's quirks (for the
simulated RealSense D435i: relabeling the optical-convention frame and
converting the publisher's QoS from `RELIABLE` to the `BEST_EFFORT` that
downstream sensor consumers expect), and republishes a clean, correctly
framed `sensor_msgs/PointCloud2` on `/points_map_input`. Everything
downstream, the occupancy map and through it the planner, consumes only that
generic cloud and never touches a sensor driver topic. Swapping the depth
camera for a LiDAR or a thermal-range sensor therefore means pointing this
one adapter at a different input topic and frame; nothing in the map or
planner changes.

**MapQuery.** The planner never sees the occupancy map's internal
representation: no OctoMap messages, no voxel sets, no sensor topics. It
reaches obstacle data through a three-method abstract interface:
`get_occupancy` (is this point free, occupied, or never observed),
`get_cost_at` (a graded traversal cost that is zero in open space, rises
smoothly through an inflation band, and becomes lethal within the hard
safety radius of any obstacle), and `get_clearance` (metric distance to the
nearest obstacle). The current implementation, `OctoVoxelMap`, is built from
the occupied-voxel centers published by `octomap_server` and precomputes a
Euclidean distance field on map update rather than per query. The entire
mapping backend can be replaced, whether with a fused static-plus-dynamic
map or a different occupancy engine, and every planner stage keeps working
unchanged, because the stages only ever ask those three questions.

**The planned trajectory (`/planned_trajectory`).** The planner's sole
output to the flight side is a single clean stream: a timed,
collision-checked, dynamically feasible `trajectory_msgs/MultiDOFJointTrajectory`
with position, velocity, and yaw at each point. The executor that flies it
(`trajectory_follower`, which turns it into PX4 OFFBOARD setpoints) is just
its first consumer. A future reactive layer, such as a fast
obstacle-dodging override, can subscribe to or intercept this same topic
without the planner or the follower being modified. The contract is the
interface itself rather than the node behind it.

**One author for `map → base_link`.** The drone's authoritative pose, the
transform from the world frame to the body, is published by exactly one
source: PX4's EKF2 state estimator, via the pose bridge. This is a standing
rule rather than an accident of the current wiring: two sources publishing
pose unfused produce two disagreeing worlds, and every spatial guarantee in
the system (where obstacles are, where the drone is relative to them)
silently rots. When vision is added to the estimate, it is fused into EKF2
as one more measurement, never published as a competing transform.

---

## The planner: global search, then refine

The planner is a global search-and-refine planner rather than a local
reactive controller. On each goal it searches the full known map and emits
one complete plan from the current pose to the goal. It is written from
scratch behind the seams above, with no wrapper around an off-the-shelf
planner, precisely so that each stage can be reasoned about and swapped
independently. The pipeline is three stages, assembled by name from
configuration, so replacing a stage is a one-line registry entry plus a
parameter, with the other two stages untouched.

![Planned overflight of the cube obstacle with the planner's solve time overlaid](../assets/pathfinding-solve-time.png)

**Stage 1, search (`WeightedAStarSearch`).** A weighted A\* search over a
26-connected 3D lattice laid over the map at a 0.20 m planning pitch
(coarser than the 0.10 m map voxels; every lattice cell is validated through
MapQuery). The search is bounded to the box spanning start and goal plus a
margin, and to the platform's altitude band. Edge cost is step length scaled
by the graded inflation cost at each end, so cells near obstacles are
traversable but expensive: a tight gap is passable when it has to be, and
avoided when there is room. The heuristic weight is 1.0, plain optimal A\*;
the weight is a parameter kept for later tuning and unused today. The
lattice path is then greedily shortcut by line-of-sight, with shortcuts
accepted only across low-cost space, so pruning can never drag the path into
the inflation zone. Output: a collision-free polyline of waypoints.

**Stage 2, representation (`BSplineRepresentation`).** The waypoint polyline
is turned into a smooth geometric curve: a clamped uniform cubic B-spline,
the standard construction from the MAV trajectory-planning literature.
Clamped knots mean the endpoints are hit exactly; the convex-hull property
means the curve stays near the collision-free polyline but may cut corners.
Corner cuts are not hidden; they are explicitly left for the next stage to
catch. Long segments are subdivided before fitting so the curve stays close
to the polyline. Output: a smooth, still-untimed trajectory, carrying the
original polyline so the refinement stage has a known-safe fallback.

**Stage 3, refine (`CheckAndFixRefinement`).** This stage makes the smooth
curve safe and flyable. First, collision check-and-fix: every sample is
checked for clearance against the map (floor of 0.35 m, which must stay
within the 0.40 m hard radius the search guarantees), and any offending
sample is blended back toward its projection on the known-safe polyline,
locally re-smoothed, and re-checked, iterating until clean. Critically,
after the fix loop the output is independently re-validated sample by
sample: a trajectory that still violates clearance raises an error and is
refused rather than flown.
Then a velocity and acceleration profile is laid on, respecting per-axis
speed and acceleration limits with a zero-velocity start and end, producing
the timing. Finally yaw is set to face the direction of travel, keeping the
forward depth camera looking where the drone is going so the map keeps
filling in ahead of it.

A 1 Hz validity monitor closes the loop: it re-checks the not-yet-flown
remainder of the active trajectory against the continuously updating map and
replans from the current pose if newly observed geometry has invalidated the
path. The map's cost field is rebuilt on a throttled cadence (a floor of one
second between rebuilds), never per plan, so planning stays cheap.

**A trigger-gated upgrade ladder.** Each stage has a documented next rung,
and each rung is gated on a measured trigger rather than climbed
speculatively: search can move to a weighted or incremental variant if solve
time becomes the bottleneck at range, or to a kinodynamic search if
momentum-aware paths are needed; representation can move from B-spline to a
joint space-time optimizer if trajectory quality plateaus; refinement can
move from check-and-fix to gradient-based optimization if fix-and-smooth
quality proves insufficient in clutter; and the map can grow a transient
dynamic layer when moving obstacles come into scope. The per-plan
diagnostics the refinement stage already emits (how often the fixer fires,
pre- and post-fix clearance, solve time) are exactly the signals those
triggers read; the measured results they have produced so far are in
[verification.md](verification.md).

---

## Localization: SLAM into EKF2, and the two-stream rule

The result first: a visual-inertial SLAM system (ORB-SLAM3 in tightly-coupled
inertial mode) produces a vision pose, and that pose is fed into PX4's EKF2
as an external vision measurement, one more input alongside the IMU and
barometer, never as a competing source of truth. EKF2 remains the sole
author of `map → base_link`. This is the standard, well-supported PX4
approach to [GPS-denied flight](verification.md), and it means the aircraft flies on a fused
estimate (vision, inertial, and barometric), never on raw vision. The
bridge that carries the pose (`slam_ev_bridge`) publishes it to PX4's
visual-odometry input and publishes no transform of its own.

The subtlety is which vision signal EKF2 is allowed to see, and this is the
locked two-stream rule. A SLAM system's pose estimate really embodies two
different things at once. One is smooth, frame-to-frame local tracking: how
the camera moved since the last frame. The other is global consistency:
when the system recognizes a place it has seen before (loop closure) or
otherwise reconciles its map, it corrects accumulated drift, and that
correction arrives as a sudden jump in the pose. These two are fused into a
single published stream; there is no separate smooth-only output to tap.

The flight estimator needs the smooth one, and only the smooth one. A
global correction jump injected into the flight loop is a catastrophic
estimator event: the airframe is told it teleported several meters, and it
reacts as if that were real motion. So the smooth stream EKF2 requires is
reconstructed at the bridge instead of read from the source. The bridge
does this two ways. A discontinuity gate rejects any frame-to-frame
displacement that implies an impossible speed (above 5 m/s over the clamped
interval between samples); during a rejection the bridge publishes nothing,
because a held pose with a fresh timestamp would be fabricated
zero-velocity evidence, whereas a gap is the truth, and EKF2 simply coasts
on inertial. A persistent frame shift, the signature of a real, settled
correction, disarms the bridge outright: recovery re-derives the bridge's
frame alignment from EKF2's current pose through the full arming machinery
and increments a reset counter, so the correction reaches EKF2 as a clean
frame re-zero rather than an in-stream jump. By construction, the first
measurement after a re-arm already agrees with where EKF2 thinks the drone
is. Beyond the gate, the bridge carries further GPS-free divergence
defenses (a session-maturity arming gate, cross-checks against the IMU,
barometer, and depth stream, and a post-gap continuity check); their exact
verified status is tabulated in [limitations.md](limitations.md).

The consumers are split accordingly, and this is the whole point of calling
it two streams: the same single SLAM output feeds two consumers
differently. The map layer may consume the corrected pose raw, because a
healed, globally consistent map is exactly what you want there and a jump
in the map hurts nothing. The flight estimator gets only the gated
reconstruction. Wiring "the SLAM pose" straight into EKF2 without this
distinction is precisely the failure the rule exists to prevent.

There is a deeper reason this is safe. Collision avoidance is denominated
in local pose. The obstacle map is built from depth clouds placed using the
drone's pose, so a pose error moves the map with the drone: the planner
confidently avoids obstacles that have shifted by the same error, and the
relative geometry that keeps the drone from hitting things is preserved.
Crash-avoidance therefore depends on reliable local tracking, which
visual-inertial odometry provides, and can tolerate uncertain global pose
without crashing, because avoiding an obstacle is a local act. (A genuinely
pose-independent safety net, a reactive layer acting directly on raw depth,
is noted as a possible future addition; the current design does not rely on
it.)
