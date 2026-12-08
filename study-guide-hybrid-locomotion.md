# Study guide: hybrid/switched locomotion docs

Personal notes for reading the [`state-estimation-simulations`](https://github.com/huynhthaihoa/state-estimation-simulations) locomotion docs. Update as understanding improves.

Docs (**EKF** = extended Kalman filter):

- [hybrid_saltation_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hybrid_saltation_ekf.md)
- [invariant_saltation_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/invariant_saltation_ekf.md)
- [inchworm_zupt_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/inchworm_zupt_ekf.md)
- [inchworm_two_pad_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/inchworm_two_pad_ekf.md)
- [inchworm_two_pad_fusion_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/inchworm_two_pad_fusion_ekf.md)
- [inchworm_slip_imm](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/inchworm_slip_imm.md)
- [magnetic_inchworm_odometry_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/magnetic_inchworm_odometry_ekf.md)
- [friction_anisotropic_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/friction_anisotropic_ekf.md)
- [hexapod_gait_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hexapod_gait_ekf.md)
- [gait_phase_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/gait_phase_ekf.md)
- [gait_phase_torque_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/gait_phase_torque_ekf.md)
- [hexapod_contact_inekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hexapod_contact_inekf.md)
- [hexapod_joint_kinematics_inekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hexapod_joint_kinematics_inekf.md)
- [hexapod_redundant_leg_inekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hexapod_redundant_leg_inekf.md)
- [hexapod_camera_fusion_inekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/hexapod_camera_fusion_inekf.md)
- [skid_steer_odometry_ekf](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/docs/filtering/skid_steer_odometry_ekf.md)

For a reading order, see [Track L](https://github.com/huynhthaihoa/state-estimation-simulations/blob/main/GETTING_STARTED.md#track-l---hybrid-and-bio-inspired-locomotion-the-destination) of that repo's getting-started guide.

## 1. One frame for all of them

A legged or crawling robot switches mode: anchored/moving, foot down/up, before/after a bounce. Each doc asks what the filter should do at that switch. Ask of each doc: **what switches?** (Friction is the no-switch control. In the last row the question is not a switch but a hidden error.)

| What switches | What changes | Doc |
| --- | --- | --- |
| **The state itself** | Velocity jumps (bounce); the covariance must be carried through the jump | hybrid_saltation_ekf, invariant_saltation_ekf |
| **What you may assume** | "v = 0" (or "ω = 0") is true in one phase, false in another; "the gripping pad stays put" holds until it slips | inchworm_zupt_ekf (**ZUPT**, zero-velocity update; **ZARU**, zero angular-rate update, §5; anchor slip and a pad-sensor gate, §6), inchworm_two_pad_ekf, inchworm_two_pad_fusion_ekf, inchworm_slip_imm, magnetic_inchworm_odometry_ekf |
| **Which sensors you have** | Planted feet = velocity measurements; the gait sets how many, and when a foot lands may itself be uncertain | hexapod_gait_ekf, hexapod_contact_inekf, gait_phase_ekf, gait_phase_torque_ekf |
| (no switch) | Motion noise depends on direction | friction_anisotropic_ekf |
| (not about the switch) | A hidden error that stays constant or drifts slowly (joint offset, camera drift, wheel skid): ignore it, or estimate it as a state? | hexapod_joint_kinematics_inekf, hexapod_redundant_leg_inekf, hexapod_camera_fusion_inekf, skid_steer_odometry_ekf |

Most confusion comes from mixing up which of the first three rows applies.

## 2. One mental picture per doc

- **Saltation (bounce):** drop two balls a hair apart. Near the bounce one is still falling while the other already bounced, so their velocities have opposite signs. That gap is what the saltation matrix adds on top of the plain reset Jacobian.

  ![Bouncing point mass](figures/bounce.gif)
  ![Tumbling rigid body bouncing](figures/tumbling_bounce.gif)

- **Inchworm ZUPT:** "I'm standing still" is a free, very precise measurement, but only when it's true. Said while moving, it's a confident lie the filter believes.

  ![Inchworm, 1D](figures/inchworm.gif)

- **Inchworm anchor slip (§6):** the schedule can say "anchored" while the anchor slides. A pad sensor sees the slide, but it is also quiet while the body creeps at the ends of each extend. Trust "v = 0" only when both agree.

  ![Inchworm with anchor slip: schedule vs. pad sensor](figures/inchworm_slip.gif)

- **Inchworm ZARU (§5):** with position-only sensing, you learn the heading only by watching which way the body moves. While it stands still, the heading uncertainty can only grow, unless you also assert "I'm not turning".

  ![Planar inchworm turning while extending](figures/inchworm_turning.gif)

- **Two-pad inchworm:** nothing measures position, so the robot knows where it is only through the pad that grips. "It stays put" is free information until the pad slips, and then the whole body slides with it.

  ![Two-pad inchworm: one pad grips while the other moves](figures/inchworm_two_pad.gif)

- **Two-pad inchworm, both pad sensors:** two witnesses. A real slip moves the whole body, so both pad sensors report it; a faulty sensor speaks alone. Agreement means slip, disagreement means a fault.

  ![Both pad readings: a slip makes them agree, a fault makes them disagree](figures/inchworm_two_pad_fusion.gif)

- **Inchworm slip, IMM (interacting multiple model):** two filters run side by side, one believing "still", one "moving". Each reading shifts trust toward the one that predicted it better. If no sensor can see the slip, weighing two beliefs does not reveal it.

- **Magnetic climbing inchworm:** when the holding pad slides sideways on the wall, the whole robot slides with it and no servo angle changes. Like being carried while asleep: only a look outside tells you where you are.

- **Friction:** the robot's pad grips along its forward axis and slips sideways, so the noise ellipse is fixed to the body and rotates with the heading in the world.

  ![Crawler with a body-fixed slip ellipse](figures/friction_crawler.gif)

- **Hexapod gait:** each planted foot is a speedometer. The gait sets how many speedometers you have at each moment; a slipping foot disagrees with the others.

  ![Hexapod gaits: tripod, ripple, wave](figures/hexapod_gaits.gif)

- **Gait phase:** the robot knows when it lifts a foot, not when the foot lands. Trust the timetable and a foot still in the air is read as a speedometer: a confident, wrong velocity.

  ![Hexapod with late touchdowns and a blocked leg](figures/gait_phase.gif)

- **Gait phase, torque detector:** ask "is this leg carrying weight?" instead of "is this joint lagging its command?". Leg motion the model leaves out can feel like weight, so the rhythm is still needed to reject triggers that come too early.

- **Hexapod contact InEKF (invariant EKF):** nothing the robot senses tells it where north is, so yaw is unobservable. A good filter keeps reporting large yaw uncertainty instead of becoming confident.

  ![3D hexapod, tripod gait](figures/hexapod_3d.gif)

- **Hexapod joint encoders:** a joint whose zero is off by 1° is a ruler that starts at the wrong mark. Averaging many readings does not help, because the error is the same every time. Estimate the offset instead.

- **Hexapod with four joints per leg:** at any one pose, some combination of joint angles does not move the foot, so an offset along it is invisible there. The doc finds that it is still mostly learned while walking; the offsets that stay poorly known are those of the two outer joints.

- **Hexapod plus tracking camera:** the camera draws an accurate map on a sheet of paper that slowly slides. Treat the paper as the world and the filter is confidently wrong; estimate how far the paper has slid and the camera helps. The doc's §5 asks the same about readings that arrive late.

- **Skid-steer wheels:** the wheels must skid sideways to turn, so the robot turns less than the wheel speeds say, as if its wheels were farther apart. The filter can learn that factor once the robot turns, with a gyro to compare against.

*The seven docs without a GIF here have figures in the docs themselves. Motion-only GIFs (true motion, no filters) from each simulation's own truth generator at its defaults, seed 0. `inchworm_slip` shows the first 6 s and adds the simulated pad reading, the input the gate uses. `inchworm_two_pad_fusion` shows 8-17 s and adds both pad readings; `gait_phase` shows 8-16 s and adds the blocked leg's stance and contact-detector triggers. Regenerate: `uv run python figures/make_locomotion_gifs.py [name]` from this repo's root.*

## 3. Predict first, then run

Write down the expected outcome before running. Run from `third_party/state-estimation-simulations/` (the simulations submodule; see the README). Flags checked on 2026-12-08. Results are judged by **NEES** (normalized estimation error squared): averaged over trials, it equals the state dimension (2 for a 2-state filter) when the filter is consistent. Add `--out <file>.png` to save a figure instead of opening a window.

```bash
# Run once per terminal. These scripts don't need manif; without this line, uv looks for a ../manif folder and fails.
export UV_FROZEN=1

# Saltation: contact detected late or noisily? (doc §8)
uv run python use_numpy/saltation_matrix_ekf.py --detect-time-noise-std 0.01

# Inchworm: is NEES inside [1.83, 2.18] when the process noise covers the ramps? Which policy still fails? (doc §3)
uv run python use_numpy/inchworm_zupt_ekf.py --process-noise-std 0.5
# ...and with no motion at all?
uv run python use_numpy/inchworm_zupt_ekf.py --v-extend 0

# Inchworm §5: does ZARU still matter if the body never turns?
uv run python use_numpy/inchworm_zupt_zaru_ekf.py --omega-extend 0 --process-noise-std 0.5 --process-noise-ang-std 1.5

# Inchworm §6: the anchor slips; does a pad sensor's veto fix the schedule? (compare the slip-window NEES; add --p-slip 0 as the control)
uv run python use_numpy/inchworm_slip_gate_ekf.py

# Friction: make the pad isotropic (equal grip/slip noise). Do the three policies now tie?
uv run python use_numpy/friction_anisotropic_ekf.py --sigma-slip 0.02

# Hexapod gait: faster slip on another leg. Does the per-foot test still catch it?
uv run python use_numpy/hexapod_gait_ekf.py --slip-leg R1 --slip-speed 0.3
```

When the result surprises you, that's usually the doc's point. Example: at its defaults, the inchworm filter that applies ZUPT correctly is less well calibrated than the one that never applies it in the cruise window (NEES 16.4 vs 10.8); in the anchor window they are equal (6.1 vs 6.0).

| Experiment | My prediction | Result | Takeaway |
| --- | --- | --- | --- |
| | | | |

## 4. Reading habits

1. **Watch the GIF before the math.** Each doc embeds one or more from `assets/`. For each method, find the moment it goes wrong.
2. **Read NEES as honesty.** Above the expected value = overconfident; below = conservative (underconfident). Every doc here judges success this way.
3. **For any surprising number, find the doc's control run** (no motion, noise covering the ramps, ...), which isolates the cause.
4. **Keep three lists while reading: switch → assumption → consequence.** That is the content of this set of docs.

## 5. Open questions / notes

- (add notes here)
