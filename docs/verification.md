# Verification

**Summary:** A GPS-denied flight on vision + IMU + baro passed every bar
committed to git before the flight: true clearance 0.798 m, true goal
error 0.093 m, ATE RMSE 0.212 m. A 14-scenario batch matched 13 of 14
pre-declared maneuver classes with zero planner-code changes, and every
result in this record is scored against simulator ground truth rather
than the drone's own estimate.

This is the rigor record for the drone stack. It exists so that every
headline number elsewhere in this repo can be traced back to a test that
would have failed if the claim were false.

## Verification approach: scored against truth, committed before the flight

Two disciplines separate this record from a demo reel.

**Pass criteria are scored against ground truth, never against the drone's
own estimate.** In simulation the Gazebo ground-truth pose is available at
all times, and it is tempting to let the drone grade its own homework
("goal reached to 0.006 m" reads well). But that number is measured in the
drone's estimated frame, which is exactly the thing under test; on a
drifting estimate a flight can look flawless on its own logs and still pass
a metre from where it believed it was. So for every flight the estimator's
output is set aside at scoring time and the result is recomputed from the
simulator's true pose: true clearance to the obstacle geometry, true goal
error, true altitude over the obstacle footprint, and the
estimate-versus-truth error itself. Ground truth serves only as the ruler:
during a scored GPS-denied flight it is severed from the estimator entirely
and used afterward to grade the run.

**Safety bars are committed before the flight, never chosen after it.** The
minimum acceptable clearance, the maximum acceptable goal error, and (for
the planner-generalization batch) the expected maneuver for each scenario
were written down and committed to git before any run, so results are
judged against a pre-declared bar rather than a post-hoc rationalization.
This is the difference between "the drone cleared the obstacle by 0.8 m"
and "the drone was required, in a commit that predates the flight, to clear
it by at least 0.25 m, and it cleared it by 0.8 m."

A third habit runs underneath both: VERIFIED means proven by a test that
would otherwise fail; APPLIED means changed but unconfirmed. The two are
labeled distinctly throughout the project's working documents, and only
VERIFIED results are reported here.

## GPS-denied flight: the graduation result

The load-bearing test of the whole project is whether a graduate can fly
the pose topology it will run on real hardware: no GPS, no motion capture,
no ground-truth feed into the estimator. Just onboard vision, the IMU, and
the barometer. This is the **GPS-denied: vision + IMU + baro (stock indoor
sensor set)** configuration. The labeling is deliberate and mandatory:
horizontal position is vision-driven and vertical is vision plus baro, so
this is never described as "SLAM-only" or "vision alone."

Before the flight, the pass bars were written into the tier document and
committed to git: true body clearance to the obstacle **≥ 0.25 m**, true
minimum altitude over the cube footprint **≥ 3.25 m**, true goal error
**≤ 0.75 m**, and a clean run (no mid-flight estimator reset, no failsafe,
no divergence-defense trip). GPS carried only the bring-up excitation; it
was cut at hover, the cut verified at the fusion layer (GPS not fused,
external vision fused), and the mission was flown outbound with GPS off.

Scored against Gazebo ground truth over the mission window:

| Pre-committed bar | Measured (ground truth) | Verdict |
|---|---|---|
| True body clearance ≥ 0.25 m | **0.798 m** | PASS (3.2×) |
| True min z over cube ≥ 3.25 m | **4.091 m** | PASS |
| True goal error ≤ 0.75 m | **0.093 m** closest | PASS |
| No reset / failsafe / defense trip | all clean | PASS |

Recorded but not gating: the vision-driven estimate tracked truth to an
**ATE RMSE of 0.212 m** (mean 0.206 m, max 0.296 m) across the mission
window, with 1-second relative pose error averaging 0.019 m. Drift grew
slowly and monotonically over the flight (0.175 m to 0.245 m by quarter):
free-running drift on top of the alignment-bias floor, exactly the
predicted band and never close to the safety bar. The estimator fused
vision throughout (innovations 0.006–0.015 m, zero rejections, no
dead-reckoning fallback), and the 3D map built on the drifting pose still
placed the cube within half a voxel of truth.

The graduation flight predates the project's capture pipeline, so no
footage of it exists. The pictured flight below is a separate GPS-denied
re-flight of the same maneuver, flown five days later for demo footage in
the same configuration and under the same labeling rule. It is scored
independently, and its numbers belong to it alone: over its mission window
it was held to the same bars and passed them all, with true body clearance
**0.337 m**, true goal error **0.142 m**, and estimate-versus-truth RMSE
**0.237 m**. The table above reports the graduation flight; the figure and
this paragraph report the re-flight. Run-to-run spread of this size is
expected (the overflight crests at a different height each boot), and both
flights clear their bars with margin.

![GPS-denied flight over the cube on vision + IMU + baro, with the estimate-versus-truth error margin overlaid](../assets/gps-denied-over.png)

One caveat, characterized in [limitations.md](limitations.md): the scored
mission window (GPS cut, outbound flight, arrival, short dwell) is clean,
but a SLAM session has a finite healthy lifetime, and an aircraft that
keeps hovering well past arrival will eventually meet a session-ending
frame event. In the re-flight pictured above, such an event arrived roughly
25 s after arrival. The bridge's session-discontinuity defense fired
correctly and silenced the vision feed; the estimate error that then grew
to about 5.4 m accumulated entirely after the feed went silent, during the
blind failsafe descent and touchdown that followed. The full forensics,
including the initial misreading of this event and its correction, are in
[troubleshooting.md](troubleshooting.md) (Case 3). The event happened
outside the scored mission window of either flight; the graduation result
stands on the mission-window numbers above, and what the event actually
exposes, post-trip abort behavior, is carried as a named limitation rather
than a detection failure.

## Planner generalization: declared before, matched after

For most of its life the 3D planner had been flight-verified on exactly one
scenario (the cube over-flight), re-flown by later tiers only to test the
pose chain. The generalization batch closed that n=1 gap: **14 scenarios in
one sitting**, no resets and no aborts, with **zero planner-code changes**.

The critical discipline: the expected maneuver class for every scenario was
declared and committed to git before any scenario was run (over, around,
through, under, compound, direct). The planner then had to produce that
maneuver on first ask, with no template telling it which to pick.

Result: **13 of 14 scenarios achieved their pre-declared class.** Across 84
pre-committed checks, 80 passed. Every one of the 14 reached its goal (true
goal error ≤ 0.21 m), and true body clearance stayed **≥ 0.64 m
everywhere**, well above the 0.25 m frame-radius bar. This was the
first-ever demonstration of several maneuver classes the planner had never
been asked for: lateral avoidance around a wall (and on the
never-exercised east axis), threading through a gap, and flying under a
floating slab, plus a compound S-weave taking a declared side past each of
two staggered obstacles.

The single mismatch is itself evidence for generalization rather than
against it. Scenario s10 was declared "over" but the planner flew around
it: a deliberately close over-versus-around cost race that A\* resolved
laterally, with full margins (0.78 m clearance, 0.07 m goal error). Faced
with a near-tie, the planner abandoned the one maneuver it had ever been
proven on. That is a paper-expectation miss, recorded as such.

![Four generalization scenarios on one image: flown paths going over, around, through, and under obstacles](../assets/multi-paths.png)

## Principled routing: the cost field, and the fixer's silence

The generalization batch also answered a long-standing open question: is
the final check-and-fix stage (`CheckAndFixRefinement`) a load-bearing
collision guarantee, or a safety net the live path never actually needs?

Across the 14 scenarios the fixer fired 0 times, and cumulatively it has
now fired 0 times on real planner output across every plan ever flown. That
silence is structural, not luck. The graded cost field pushes every A\*
corridor out to roughly 0.9 m of map clearance (the measured pre-fix floor
across the batch was 0.894–1.200 m), and the B-spline smoothing deviates
from that corridor by at most about 0.06 m. The fixer only triggers below
0.35 m of clearance, so there is a standing ~0.5 m buffer between what the
upstream stages produce and what would ever fire the repair stage.

One scenario made this vivid. Offered a 1.4 m gap it was legally allowed to
thread down the centre, the planner instead bought clearance with altitude:
it threaded a high arc, trading the tight lateral slot for vertical room,
and still cleared everything by 1.00 m. That is the cost field choosing the
safer route, not a rule. The fixer's true firing regime, enclosed passages
where the best achievable clearance approaches the trip threshold, cannot
even be produced in an open-top world, because the planner always has the
option to escape upward. It stands verified-functional (proven to fire
correctly under adversarial injection) with zero observed live work.

![Graded cost field rendered around an obstacle, with the planned path riding the outer rim of the inflation band](../assets/cost-field-around.png)

## Phase progression: what each step proved

Each phase closed with a VERIFIED result, a test that would have failed if
the claim were false, before the next began.

| Phase | Proved | Key scored number |
|---|---|---|
| 3: Vision SLAM | A vision-only SLAM system runs on the simulated camera streams | ORB-SLAM3 live on the sim D435i |
| 4: Obstacle avoidance | Obstacle enters the map and the planner routes around it on EKF2 position | detect, then plan around |
| 5.1: 3D map | The sensor-to-map half is correct: the cube maps to occupied voxels in the right place | within half a voxel (0.05 m) of truth on every face |
| 5.2: 3D planner | First 3D avoidance flight: flew over the cube, a maneuver a ground-robot planner structurally cannot do | ≥ 0.50 m true clearance, goal to 0.02 m |
| 5.3: Pure-3D stack | The 2D flattening branch could be removed with no regression | cube over-flight re-flown 6/6 |
| 5.5a: SLAM track-only | The visual-inertial tracker is accurate against ground truth, and stays isolated (broadcasts no TF) | ATE 0.056 m |
| 5.5b: EV fusion | EKF2 genuinely fuses the vision pose, proven by innovation telemetry rather than by inspection | fused ATE 0.172 m |
| 5.5c: GPS-denied | The full hardware pose topology flies a mapped 3D mission safely with GPS off | clearance 0.798 m, goal 0.093 m, ATE 0.212 m |
| Stage 1: Generalization | The planner generalizes across maneuver classes, driven by cost rather than template | 13/14 pre-declared classes matched |

The chain builds from "the camera can track" to "the aircraft can fly a
mapped avoidance mission with no external position reference at all."

---

## Unverified / carried caveats

- **Pre-commit of the exact 5.5c bar values.** The pre-committed-bar
  discipline is documented and the bar values live in the tier document
  committed before the graduation flight; the numeric bars themselves are
  read from that document rather than from a diff isolating the moment they
  were written, so the specific "committed before the flight" claim rests
  on the documented practice and commit ordering, not on a line-level git
  bisect.
- **The post-arrival session-event account** comes from the pictured
  re-flight, not from the July-17 graduation flight itself. It is cited to
  characterize behavior outside the mission window; the forensics live in
  [troubleshooting.md](troubleshooting.md) and the operating-envelope
  consequences in [limitations.md](limitations.md).
- **All numbers here are sim-scored.** Ground truth is a simulator luxury;
  on hardware there is no such ruler, and the sim's visual density, IMU
  fidelity, and companion-compute headroom are all more forgiving than a
  real airframe. What sim verification does and does not cover for hardware
  is enumerated in [limitations.md](limitations.md).
