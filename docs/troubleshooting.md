# Troubleshooting: case studies in surfacing our own failures

**Summary:** Five real debugging episodes from the GPS-denied localization
work, each recorded as symptom, diagnosis, fix, and lesson: a smooth
divergence that defeated a frame-to-frame gate, a velocity-kick hole found
in a shipped defense, an event verdict overturned by a recovered log, a
timestamp-epoch trap, and a client hang that looked like a dead simulator.
Every number traces to a recorded flight or replay.

A localization stack that flies a drone blind is only trustworthy to the
extent that it finds its own failure modes before they find the aircraft,
including the ones hiding inside its own defense code. That is what these
cases document.

---

## Case 1: a slow divergence that a frame-to-frame gate could not see

**Symptom.** During external-vision fusion (GPS still on as a safety net),
the aircraft physically flew **51.9 m from origin**, with a true-altitude
dip to 0.86 m, before GPS recovered it. The vision bridge's
(`slam_ev_bridge`) own discontinuity gate never fired.

**Diagnosis.** The gate rejected sudden jumps: implausible frame-to-frame
steps. But the failing SLAM session diverged smoothly, from ~0 to ~9 m/s
over ~20 s. Every individual step was small enough to pass the gate, so the
slow head of the divergence was fused. Worse, the flight controller's
fusion logic, on a persistently failing innovation, reset position onto the
vision measurement (`resetHorizontalPositionTo`), which defeats the
innovation gate entirely, and the position controller then dutifully flew
the drone to the bad estimate. The GPS safety net did exactly its job: the
event was observable and recoverable precisely because the net was on.

**Fix.** Two hardenings, both then verified live:
- **Re-anchoring became a full re-arm.** No fast re-alignment path
  survives; a persistent rejection disarms the bridge and recovery goes
  through the complete arming machinery (20 s maturity plus stability and
  tilt gates).
- **An absolute EV-vs-EKF2 disagreement guard** (sustained gap > 1.0 m for
  > 1.0 s disarms and silences the feed). A later divergence was cut at a
  1.77 m gap after 1.13 s: peak deviation 2.94 m, no reset, no excursion,
  versus 51.9 m before the guard existed.

**Lesson.** A gate on instantaneous change cannot catch an accumulating
error; you need a check on accumulated disagreement against an independent
anchor. The fix also flagged its own successor problem honestly: this
guard is GPS-anchored, so with GPS cut it becomes self-referential (the
EKF2 estimate is now itself the fused vision) and cannot serve. That
limitation was
recorded as a carried condition into the GPS-denied tier rather than
glossed, and it is what produced the
[non-circular IMU, baro, and depth checks](limitations.md) that replaced
it.

---

## Case 2: a hole in our own defense, found by log forensics

**Symptom.** A mid-mission GPS-denied attempt crashed off-field: horizontal
error grew from 0.7 m to ~10 m in ~7 s during the descent, ending in a
touchdown outside the intended area. The bridge log had been lost (the
container was recreated between runs), so this had to be reconstructed from
the recorded pose CSV alone.

**Diagnosis (CSV forensics).** The vision stream tracked truth well until
the overflight climb, then degraded: intermittent rejection hiccups, then a
0.57 s publish gap, then a single post-gap sample carrying a 0.85 m lateral
step. That step sat inside the post-gap gate allowance (5 m/s × a 0.2 s
clamp = 1.0 m), so it was admitted. Admitted as one sample, it was fused as
a **~1.5 m/s velocity kick**, immediately followed by permanent vision
silence. EKF2 then coasted, unaided, on that kicked velocity. The clamp did
exactly what it was designed to do; the design had treated 1.0 m as a
*position* bound and missed that a 1.0 m step delivered in one sample is
also a *velocity* injection, delivered at the worst possible instant, just
as the estimator was about to lose vision and dead-reckon. A 1 m position
error is survivable; 1.5 m/s of velocity error integrating unaided is not.

**Fix.** A **[post-gap re-entry continuity check](limitations.md)**: the first sample after a
publish gap must agree with the IMU-integrated displacement across the gap
(non-circular, because the accelerometer never saw the vision stream), or
it is treated as a frame shift and never fused. On the real logged data
with the check on, the kick sample is rejected (`mismatch=0.493` vs
`tol=0.326`) and never published; the control run with the check off fuses
it and reproduces the live crash mechanism. The one-sample difference *is*
the velocity injection. The check was later live-verified by injection as
well.

**Lesson.** This was not a blind spot we knew about. It was a hole in a
defense we had already built and shipped, found by replaying our own crash
against our own code. Finding it required treating a lost-log crash as a
forensics problem instead of writing it off as a bad session.

---

## Case 3: when the logs contradicted our conclusion, and we corrected it

**Symptom.** A pair-flight's post-arrival tail showed a 5.4 m estimate
excursion and a 2.35 m physical displacement. The initial reading was:
"slow drift, defenses stayed silent; this is the documented
constant-velocity blind spot manifesting in the field."

**Diagnosis.** Before implementing anything against that conclusion, the
bridge log was recovered from the container (ahead of the reset that would
have destroyed it). It said the opposite. The session-discontinuity defense
had fired correctly: the raw SLAM frame jumped **12.05 m** at t=1473.876,
and at that exact stamp the bridge logged
`disarm reason=session_discontinuity`, which is precisely where the
recorder's vision stream ends. The bridge had gone correctly silent; the
recorder had not died. Pre-disarm, vision-vs-truth error never exceeded
0.22 m. All of the 5.4 m estimate excursion and the 2.35 m physical motion
accumulated after the vision went silent: the physical motion was the
characterized failsafe descent, and the estimate excursion developed during
and after touchdown.

**Fix / correction.** The verdict was rewritten: a natural 12 m session
jump was caught and safely aborted, and the harm narrative belonged to the
abort window, not to a detection failure. In the project's own words, a
defense working had been recorded as a defense failing: an under-crediting
miscalibration, now fixed. The same forensics pass overturned a second
wrong inference from the same sessions, that a session which armed at an
odd alignment yaw (−19°) was therefore bad. Its fused stream in fact
matched ground truth to within 11° of heading and to centimeters; the
origin was simply rotated and the alignment compensated correctly. "−19° =
bad session" was correlation, not cause, and the yaw check was demoted to a
protocol tripwire with a documented false-refusal risk.

**Lesson.** Read the log before you believe your own narrative, especially
a narrative that flatters a known limitation. Two events initially
attributed to the [constant-velocity blind spot](limitations.md) turned out to be neither
one; the blind spot remained real but unexercised, and the defense work was
re-scoped to what the evidence actually showed rather than what was
assumed.

---

## Case 4: the external-vision timestamp epoch trap

**Symptom.** Feeding SLAM pose to the flight controller as external vision,
the naive approach of stamping each message with the simulation clock is
silently wrong. The estimator would mis-fuse or reject with no obvious
error.

**Diagnosis.** The XRCE-DDS bridge's time-sync layer translates the flight
controller's internal timestamps onto the agent wall-clock epoch on the
outgoing telemetry. Measured directly: local-position timestamps read as
wall-clock (~1.78×10⁹ s) while the sim clock read ~2.5×10³ s, an offset of
~1.78×10⁹ s. An external-vision message stamped with sim time lands in a
totally different epoch from everything the estimator is fusing.

**Fix.** The vision bridge translates its outgoing stamps: the offset is
estimated as the maximum over a recent window of (telemetry timestamp −
sim-now), where max is robust because receipt latency only ever biases the
estimate low. Alignment pairing is done against the sim-epoch SLAM pose
stream, never against the wall-epoch local-position stamps. (A residual
followed from this: the incoming deserializer clamps stamps to arrival,
leaving pipeline latency unmodeled. This was later addressed by measuring
the latency and setting the estimator's external-vision delay parameter to
~60 ms at a clean boot.)

**Lesson.** Timestamp epochs are exactly the kind of thing that must be
verified empirically, never assumed. The whole class of frame- and
time-convention bugs on this project has been resolved by measuring the
live system rather than hand-deriving what it "should" be.

---

## Case 5: a CLI hang that looked like a dead simulator

**Symptom.** Gazebo model spawn/delete commands via the classic CLI hung
indefinitely: no output, full timeout, even on a fresh boot. Every instinct
said "Gazebo is broken."

**Diagnosis.** It wasn't. Physics were stepping, the clock was advancing,
the transport topic list responded, and the stats stream was healthy; the
server was entirely fine. What had hung was the transport client the CLI
uses to talk to the server, not the server itself.

**Fix.** Bypass the CLI entirely: use the in-process factory services
(`/spawn_entity` / `/delete_entity`) exposed by the simulator's own ROS
factory plugin, which the running server already loads. The acknowledgment
then comes from the server process directly rather than from a CLI exit
code that may never arrive.

**Lesson.** Don't accept a client's silence as a server's health signal.
Isolating client versus server, by checking the things the server publishes
before condemning the server, turned a "the simulator is broken, burn a day
on it" dead end into a one-line workaround.

---

## Anything not independently verifiable here

Stated so the record is honest about its own limits:

- **Case 2's diagnosis rests on CSV forensics, not a live bridge log**; the
  log was lost when the container was recreated. The reconstruction is
  strongly corroborated (the offline replay reproduces both the crash with
  the check off and the block with it on), but the original in-flight
  bridge log for that specific attempt does not exist.
- **The offline replays emulate the inertial, baro, and depth inputs from
  ground truth** (there is no flight controller in the replay loop). They
  validate the gap-continuity logic and the false-positive behavior on
  clean windows; they do **not** validate the baro or depth checks, whose
  only accepted validation is live injection.
- **All timing and offset figures are from specific recorded runs** on one
  simulated platform. They demonstrate the mechanism; they are not a
  distribution and are not claimed to transfer unchanged to hardware.
