# Limitations: the precisely-scoped sim-to-real gap

**Summary:** Bring-up still requires GPS (only the cruise is proven
GPS-free), horizontal drift below ~0.5 m/s remains undetectable by
design, sensor, IMU, and compute realism are unmeasured against real
hardware, GPS-off missions must be short and outbound-only, and the
aircraft's post-defense-trip behavior has three contradictory outcomes on
record. That last item is a hard prerequisite: hardware flight testing
does not start until a single, forced, verified trip response exists.

This project graduated a GPS-denied autonomous flight in simulation: an
ORB-SLAM3 (visual-inertial) pose, gated and aligned into PX4's EKF2 as an
external-vision estimate by the vision bridge (`slam_ev_bridge`), flying a
3D obstacle-avoidance mission on **vision + IMU + baro** with GPS fusion
verifiably switched off, measured against ground truth
([verification.md](verification.md)). This document is an honest account
of what the simulation has not yet proven, and therefore exactly where
real-hardware collaboration is load-bearing.

What follows is a list of open questions, not of things that are broken. The pose, mapping, planning, and flight layers are
architecturally complete, and the defense stack in its current form has
been verified against every divergence and frame-shift event on record,
injected and natural. One real event did get through a defense as
originally built (a mid-mission crash whose mechanism was found by log
forensics and closed; see [troubleshooting.md](troubleshooting.md),
Case 2), which is why "in its current form" is part of the sentence. What
remains is a bounded set of sensor-realism, compute-realism, and
operating-envelope questions that a sim on synthetic imagery structurally
cannot answer. These are the seams where a hardware partner's flight data,
airframe, and companion computer close the loop. We know precisely what
each one is, and the fusion layer is designed so that closing them means
adding a measurement, never re-architecting.

---

## 1. Bring-up requires an absolute reference (structural)

The graduation flight cut GPS after takeoff, at hover, before the first
mission leg. That ordering is not a convenience; it is forced by three
facts that all point the same way:

- **Visual-inertial initialization needs flight excitation.** ORB-SLAM3's
  inertial mode requires sustained acceleration (empirically at least
  ~0.5 m/s² off gravity) to build a metric map. It cannot initialize on
  the ground; an in-place hover starves it ("not enough acceleration").
  Init only ever succeeded on a genuine takeoff climb.
- **OFFBOARD takeoff needs a position estimate to exist first.** The
  flight controller will not fly a position mission without one, so
  something has to provide pose during the very climb that SLAM needs in
  order to start producing pose.
- **The unaided climb would outrun the safety gate.** EKF2's no-aiding
  timeout is 5 s; the bridge's session-maturity arming gate deliberately
  withholds arming for 20 s of continuous stream. A GPS-free climb would
  hit the 5 s cliff long before the 20 s gate could ever arm the vision
  feed.

So GPS carries bring-up (takeoff, SLAM init, bridge arm, EV fused), then
is cut at hover, and the cut is verified at the fusion layer before any
mission leg. There is **no current GPS-free bring-up solution in this
stack.** Real indoor bring-up, whether hand-excitation before launch, a
flow-assisted takeoff, or a pre-built map to relocalize against, is a
genuine open problem and a Phase 7 (hardware) item.

---

## 2. The constant-velocity divergence blind spot, and what has been done about it

The one estimator-safety residual we understood from the start is this: a
SLAM pose that diverges from truth at near-constant velocity carries no
fake acceleration, and the primary non-circular defense, an
IMU-consistency check comparing EV-implied Δv against the integrated
accelerometer, is by construction blind to it (there is nothing anomalous
for the accelerometer to disagree with). Ramps below IMU-integration noise
are equally invisible to it.

This is the place where it is easiest to overclaim, so here is the actual
verified status of each defense, no more:

| Defense | Target class | Verification status |
|---|---|---|
| **IMU-consistency check** (EV Δv vs integrated accel, 0.5 m/s / 2 s) | *Accelerating* divergence (the proven 5.5b ramp class) | **Live-verified** by injection (detected the ramp at ~1.1 s). Blind to constant-velocity by design. |
| **Baro-vs-EV height check** | Vertical constant-velocity drift | **Live-verified** by injection (0.35 m/s vertical drift caught ~3 s after onset); the first live coverage of a constant-velocity mode, on the vertical axis. |
| **Depth-vs-claimed-motion check** | Horizontal constant-velocity drift, incl. closed-loop cancellation | **Live-verified** by injection after two bridge fixes. Has a **detection floor**: drift < ~0.5 m/s over this scene, or motion where the scene is beyond the depth cap, remains undetectable by design. |
| **Post-gap re-entry continuity check** | A post-gap sample fusing as a velocity kick (see [troubleshooting](troubleshooting.md), Case 2) | **Offline-verified** on the real logged event *and* **live-verified** by injection. One near-ceiling tolerance-race residual remains (IMU-backstopped within 0.5 s). |

Two honesty caveats the project holds itself to:

- The **baro and depth checks were built as defenses against plausible
  classes, not against a logged field event.** Both real divergence events
  on record were caught by other layers (see
  [troubleshooting.md](troubleshooting.md)). So these two are
  injection-verified to detect their target class; they are **not**
  credited with having saved a real flight, and we do not claim they would
  have.
- The **depth check's validation is live-injection only.** Offline replay
  can fit its thresholds but cannot validate it, and we treat it that way.

Net: the catchable constant-velocity modes are now bounded in sim
(vertical via baro; horizontal above the depth floor via depth). The
residual that survives is **horizontal drift below the depth check's
~0.5 m/s floor, or in geometry where depth gives no coverage.** The honest
closer for that residual is a drift-bounding measurement rather than more
software gating: a downward optical-flow sensor bounds ground velocity at
the source, and a downward rangefinder bounds height absolutely. EKF2
already supports both as stock fusion inputs, and the fusion layer was
deliberately built not to foreclose them. That is a hardware integration,
and it is where a partner's sensor suite directly retires this risk.

---

## 3. Sim sensor and IMU realism

Every number in the localization results is conditioned on synthetic
sensor data that is cleaner than any real sensor will be:

- **Camera.** The sim imagery has no motion blur, no rolling-shutter skew,
  and no lighting variance. Real cameras have all three, and all three
  degrade feature tracking exactly when the drone is moving fast, which is
  when good pose matters most. The drift and false-loop-closure numbers
  reported are a function of this world's visual density; they are one
  sim-specific data point, **not a system property** that transfers
  unchanged.
- **IMU.** The sim IMU has no bias instability, no vibration coupling, and
  no thermal drift. The IMU-consistency and baro checks were tuned against
  a clean inertial signal; real IMU noise both raises the floor of what
  those checks can distinguish and changes how fast unaided dead-reckoning
  diverges.
- **Scene.** The repetitive synthetic ground texture is what produces this
  world's false-loop-closure behavior. Real scenes tend to be more
  distinctive (fewer false matches) but also less controlled (more genuine
  perceptual aliasing in some environments). The thing that transfers is
  the *class* of failure, not its rate.

None of this is fixable in simulation by trying harder.

---

## 4. Companion-compute is unknown

SLAM in the sim ran on a desktop-class GPU (RTX 3080), not on the
constrained companion computer a real airframe would carry. Two things
follow that the sim has not measured:

- **Real-time margin on real hardware.** The pose pipeline's latency
  budget (currently modeled at ~60 ms and compensated in the estimator's
  external-vision delay setting) is a desktop-GPU number. A companion
  computer changes it, and the compensation has to be re-measured against
  the actual platform.
- **Long-mission behavior.** No extended-duration or large-loop-closure
  mission has been exercised. Map growth, relocalization cost, and
  loop-closure timing at scale are all untested, and they are
  compute-bound.

The processor is a platform choice we have intentionally left open (the
whole architecture is designed for platform-agnostic transfer), which
means it is also a validation gap only a chosen platform can fill.

---

## 5. The session-mortality / outbound-only operating envelope

In this world, a SLAM session has a finite healthy lifetime. Natural frame
events, loop closures and map corrections of 0.2–0.35 m, arrived at
roughly **1–4 minutes of session age**, almost always on a
**return-to-origin view** (re-seeing the start area triggers a map
correction in a repetitive scene); one arrived on an overflight crest
during the hardening battery. A harsher variant was also seen: a loop
closure on a revisit leg killed the SLAM process outright (a segfault),
not just its map. Session loss can be a map jump or a dead process.

With GPS off, any such event is, correctly, a **mission abort**: re-arming
needs 20 s of session maturity plus a 3 s stability window, far more than
the 5 s no-aiding cliff allows, so there is no in-flight recovery. We
deliberately did **not** build a sub-5 s in-flight re-anchor, because it
would gut the very session-maturity defense the design depends on. A frame
reset relabels the origin without restoring confidence; only a measurement
restores confidence.

The operating envelope that falls out of this is concrete: **GPS-off
missions must fly promptly after arming, stay inside a session's healthy
window, and be outbound-only** (avoid return-to-start legs). The
graduation overflight (~40–75 s, outbound) fits comfortably. A long survey
with revisits does not, and would need the drift-bounding sensor of §2
plus scene-distinctiveness work before it is safe.

---

## 6. Defense-trip abort behavior is ambiguous: a hard hardware prerequisite

This is the single most important item on this page, and it is the reason
indoor hardware flight is explicitly gated.

The defense stack reliably detects and suppresses a diverging pose. What
happens to the aircraft after a trip is, today, **not a single defined
behavior.** Three mutually contradictory post-trip outcomes are on record:

1. **NOAID failsafe descent to touchdown** (~0.8 m/s, sub-meter drift
   ≤1.35 m from a hover abort). This is the characterized, benign case.
2. **Blind ALTCTL hover**: on one trip the aircraft held altitude, armed
   and blind on IMU alone, for ~15 minutes until GPS was restored and a
   landing was commanded manually. It never came down on its own.
3. **Post-trip coast-chase**: on another, position control followed the
   dead-reckoned estimate ~12 m in ~20 s until GPS restore.

Log forensics sharpen this further: the benign sub-meter drift is a
hover-abort number. When a trip fires at mission speed and altitude with a
corrupted velocity state already fused (a velocity kick fused a moment
before silence; see [troubleshooting.md](troubleshooting.md), Case 2),
unaided dead-reckoning dragged the aircraft roughly 10 m horizontally in
about 7 s during the blind descent, and touchdown was off-field. The
excursion analysis makes clear why this now dominates: with the detection
fixes in place, the poison window before a trip is bounded to about 1 m,
but the post-trip coast accrues entirely after detection, while EKF2
dead-reckons on a velocity error that detection cannot un-fuse and no
absolute reference exists to arrest. The dominant residual risk has
therefore moved from detection to abort semantics.

Indoors, a blind hover or a multi-meter coast-chase is arguably worse than
a descent: the descent ends the flight; the other two keep a blind
aircraft moving. The root cause of the mode divergence is state-dependent
and was deliberately not chased in simulation, because the fix belongs on
the real platform.

**Therefore: a single, forced, verified defense-trip response (a
forced-landing-on-trip or equivalent) is a prerequisite for indoor
hardware flight. Phase 7 does not begin flight testing until it exists.**
This is where a hardware partner's airframe, failsafe configuration, and
controlled test environment are indispensable; the behavior can only be
forced and verified on the real thing.

---

## Open threads and anything not independently verifiable

Stated plainly so nothing here reads as more settled than it is:

- **Post-touchdown height-estimate divergence (unexplained, n=2).** After
  landings that followed a large dragged-EV excursion, the EKF2 height
  estimate drifted to implausible values (−4.6 m in one case, about −1 m
  on the ground in another, the latter blocking re-arm) with baro
  nominally fused. Baro should have anchored Z and did not. Root cause not
  found; recorded so that if the same signature appears on hardware, this
  is the prior observation.
- **The defenses' effectiveness is bounded by the injections that
  exercised them.** Detection is live-verified on each axis it was
  designed for, but an injection is a model of a failure, not the failure
  itself. Real divergence modes may not match the injected profiles.
- **All localization accuracy figures (ATE ~0.06 m tracking-only, ~0.17 m
  fused, ~0.21 m over the GPS-off mission window) are single-world,
  single-run-class numbers** against zero-noise sim ground truth. They
  indicate the stack works; they are not a distribution and do not predict
  hardware accuracy.
- **The ~60 ms pipeline-latency compensation is a desktop measurement**
  and has not been validated on companion compute.
- **No long-duration or large-loop mission has been flown**, so
  loop-closure and map-scaling behavior at mission length is unmeasured.
