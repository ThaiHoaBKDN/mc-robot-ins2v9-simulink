# HOWTO_RUN: INS2v9 model (= INS2v8 + XY stage idle on Start -> WP1)

Model: `Tracked_UGV_ZeroKey_INS2v9_20261207.slx` in `Exp\8_zk_only_ins2v9\` (built 2026-12-07 from Exp\7, INS2v8).
**You edit one file: `setup_run.m` of THIS folder** (8 short sections). Gains and thresholds are in `params_internal.m`.
Build report: `TBH\00_admin\ins2v9_build_20261207\BUILD_REPORT.md`; change vs v8: `CHANGES_v9.md`; v8 vs v7: `CHANGES_v8.md`.

**INS2v9 = INS2v8 + one setting `U.xy_first_wp` (setup_run section 8, default 2).** On Line legs whose target WP index is
below `xy_first_wp` the stage target stays exactly at the centre `xy_stage_c` (no pen motion on Start -> WP1). From WP1 ->
WP2 on, the stage works as in v8. Robot control is unchanged (bit-exact to v8 in the offline replay of 8 pf-43 runs);
`xy_first_wp = 1` gives v8 bit-exact in every column. Logs go to `Exp\8_zk_only_ins2v9\logs` (config.json
`model_version 'v9'`, `user.xy_first_wp`; same 222 columns).
**Pen node (`00_admin\pen_servo_study_20261204\draft\pen_logic_node.py`, one file for v8 and v9): with v9 start it with
`-p sim_version:=v9`** (setup_run prints the exact TP line). The stage target never leaves the centre on Start -> WP1, so
every Line episode the node sees is drawn; `sim_version:=v8` would skip WP1 -> WP2. Never `v9` with Simulink v8
(Start -> WP1 would be drawn). Procedure: `00_admin\pen_servo_study_20261204\LAB_PROCEDURE_pen.md` (v8 / v9).
**INS2v8 (Exp\7) stays the version to run** until the owner confirms good robot results with v9.

---- INS2v8 text (still valid for v9 except folder / model names) ----

INS2v8 = INS2v7_XY with every selector fixed to the value of the reference run 20261202_094904 and the unused branches
removed. With the same settings the controller output is **bit-exact** to INS2v7_XY (offline replay of the 8 pf-43 v7 runs).
Logs go to `Exp\7_zk_only_ins2v8_simple\logs` (config.json `model_version 'v8'`, log schema 8, same 222 columns).
**INS2v7_XY (Exp\6) stays the fallback** until the owner confirms good robot results with v8.

Fixed (no setting any more): `zk_only`, INSMODE 2, heading ZK body_z + `zk_abs` (keep the robot STILL >= 1 s before READY),
PF prediction zk_vel + pf_pred_hold, Line law `traj` (Ky 2, v_ref = v_max_run), turn controller v2 (kick v3, tuning v3),
allocation v3 (deadband 60/45/60/55 us, inverse consistent), corner hold `wp`, 180 deg turns `cw`, turn_track_fb monitor +
25 s turn watchdog, wp_switch fixed. Still settable: WP, **use_pos_filter (1 = p_hat, 0 = raw ZeroKey; section 3)**, tag_offset,
v_max_run, safety_preset (test/full), turn_u_run_us, turn_t_lead_s, crab_ff_deg, **live_plots ('off' / 'timer', dash_rate_hz;
section 6b)**, pacing_check (warn/stop), XY stage (xy_enable 0/1, r_pen0, xy_stage_c, xy_lim, xy_rate).

Post-run figures (plot_final_results_v6.m + plot_heading_v8.m + plot_zk_pf_v7.m of this folder; IEEE style, owner
approved 2026-12-05): PNG 600 dpi in `logs\<run>\plots\`, Times New Roman 8 pt, no titles (captions in
`plots\CAPTIONS.md`), Line legs in the segment colours, Turning grey; raw ZeroKey = light purple DOTS (new samples only),
filtered / controller position = lines. Test copy of 094904: `00_admin\v8_plots_ieee_20261204\test\`.

| File | When | Content |
|---|---|---|
| R1_ZK_health | always | (a) p1 = z, (b) p2 = x: raw ZK (dots) + p_hat; (c) pf with % pf 43 |
| R2_Trajectory | always | (a) wall plane, equal axes (centre by mode / leg, reference path WP to WP, pen, robot outlines); (b) same x range, z stretched; (c)... cross-track vs distance per Line leg (Start->WP1 omitted), +-6 mm window, +-5 mm dashed, +-1.5 mm dotted |
| R3_Cross_track | xy_enable 0 | centre cross-track vs time: (a) full, (b) zoom +-5 / +-1.5 mm; RMS per leg in the legend |
| R4_Cross_track_statistics | always | per Line leg (Start->WP1 omitted): mean +- std, RMS, % within +-5 mm (bars) and +-1.5 mm (triangles); all legs in `error_stats_pen_centre.csv` |
| R5_Heading | always | (a) ZK psi, Xsens (aligned at ARM), reference; (b) error, clipped +-20 deg; (c) Line error zoom +-5 deg; (d) ZK - Xsens with +-5 deg |
| R6_Angular_rate | always | omega_cmd = w_cmd / k_w, omega ZK, omega Xsens [rad/s]; error omega_cmd - omega ZK |
| R7_Forward_speed | always | v_cmd, v; error |
| R8_Commands | always | steering W, PWM left / right (1500 line), mode, wp_idx |
| R9_Position_filter | use_pos_filter 1 | innovation + rejected samples + gate; abs(p_hat - raw) |
| R10_XY_stage | xy_enable 1 | stage X (forward), Y (left): s*, s_cmd, /stage/pos, travel, clamp |
| R11_Pen_and_centre_cross_track | xy_enable 1 (replaces R3) | pen and centre cross-track, each full + zoom +-5 / +-1.5 mm |
| diag_D1_Traj_law, diag_D2_Pacing | always | traj law (lead, e_y, e_theta, law v, law omega); pacing ratio |

Command Window: cross-track table per leg (`<=5mm %`, `<=1.5mm %`), heading RMS per Line leg, PF reject share.

Model reading aids: each top-level subsystem has an IN / DOES / OUT note; long connections inside a subsystem use LOCAL
Goto/From (tag = signal name); mode-subsystem ports carry units; every logged signal: `SIGNALS.md`.
A fixed selector given with another value (old setup_run copy) stops the Run with a message.
Stop the model BEFORE you release CH6.

## 1. Switching INS2v8 / INS2v9

A **path guard** in `setup_run.m` and in the model InitFcn stops the Run before anything is sent if any of these is true:

- `setup_run` or `params_internal` resolve outside `Exp\8_zk_only_ins2v9`;
- `Exp\1` ... `Exp\7` is on the path;
- one of those folders is the current folder.

```matlab
close_system('Tracked_UGV_ZeroKey_INS2v8_20261204')               % if open (save your edits first)
E = '<path-to-project>\Exp';   % folder that contains 8_zk_only_ins2v9
p = strsplit(path, pathsep); p = p(contains(p, {'1_zerokey_xsens_imu', '2_zk_only_ins2v3', '3_zk_only_ins2v4', '4_zk_only_ins2v5', '5_zk_only_ins2v6', '6_zk_only_ins2v7_xy', '7_zk_only_ins2v8_simple'})); if ~isempty(p), rmpath(p{:}); end
cd(fullfile(E, '8_zk_only_ins2v9'))
clear setup_run params_internal xy_pen_ctrl_step_v7
which setup_run          % must print ...\Exp\8_zk_only_ins2v9\setup_run.m
setenv('ROS_DOMAIN_ID', '63')   % do not forget (runs 20261205_151748 / 151928 got no ROS data without it)
open_system('Tracked_UGV_ZeroKey_INS2v9_20261207')
```

**Back to INS2v8:**

1. Close the v9 model.
2. `rmpath` any `8_zk_only_ins2v9` entry.
3. `cd(fullfile(E, '7_zk_only_ins2v8_simple'))`, then `clear setup_run params_internal`; pen node back to `skip_lines:=1`.

> Sections 1a-4 and the appendices below are the INS2v7_XY text. In INS2v8 the setup_run section numbers changed
> (XY stage = section 8) and every selector described there is FIXED at the value above.

## 1a. XY stage (INS2v7_XY, setup_run.m section 12)

| Setting | Default | Meaning |
|---|---|---|
| `U.xy_enable` | 0 | 0 = INS2v6 behaviour, `/stage/target_pos` not published (stage node not needed); 1 = stage active |
| `U.r_pen0` | [0 0] | [fwd left] m, pen tip with the stage at its centre, relative to the robot centre. **TO BE MEASURED** |
| `U.xy_stage_c` | [25.4 25.4] | mm, stage centre X, Y |
| `U.xy_lim` | [0.5 50.3] | mm, command clamp, both axes (travel 0–50.8) |
| `U.xy_rate` | 30 | mm/s, command rate limit, both axes |

What the model does (block `XY_PenCtrl/xy_pen_ctrl`, code `xy_pen_ctrl_step_v7.m`, every 0.01 s):

- Position = p_hat (tag-referenced controller position, PF_Switch output), heading = the control heading psi.
  Raw ZeroKey is not offered (XY step 0 replay: unusable).
- Line_Tracking: the stage target s* puts the pen on the current segment WP1 → WP2. Other modes: stage centre.
- Then clamp to `xy_lim`, then rate limit `xy_rate`. The rate limit gives the ramp at each Line entry.
- Stage axes: X = robot forward, Y = robot left. Robot control does not use any stage signal.
- ROS 2 (domain 63): publishes `/stage/target_pos` (geometry_msgs/Point, x = X mm, y = Y mm, z = 0) at 20 Hz
  only when `xy_enable = 1`; subscribes `/stage/pos` (geometry_msgs/PointStamped, mm) for the log only.
- The tag is on the robot body (operator, 2026-12-01): the stage does not move the ZK tag.

**NUC terminal T5 = stage node** (only with `xy_enable = 1`). T4 stays the zk_diag recorder of the NUC docs, which must
not run with Simulink R2024b (CLAUDE.md). Note: the NUC docs (`NUC_mirror\CLAUDE.md`) also list `heading_hold.py` as T5;
that program publishes `/motor_pwm` and is not run with Simulink. Here T5 means the stage node:

```bash
cd ~/tbh_mc/xy_stage
source .venv/bin/activate
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=63
python3 zaber_stage_node.py --ros-args -p port:=/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_AG0KOYAH-if00-port0
```

**Order:**

1. Start T5 (stage node) and wait for `Homing done`.
2. Start T1–T3 as before (`~/tbh_mc/launch/run_mc.sh`).
3. Then Simulink (section 1, Run).

With `xy_enable = 0`, T5 is not needed.

**Logs (schema 8), new columns:** `s_star_X/Y` (target before clamp), `s_cmd_X/Y` (command), `xy_clamped`,
`stage_pos_X/Y` (`/stage/pos`, 0 before the first message), `stage_pos_new`, `stage_pos_age` (s since the last
`/stage/pos`, −1 = none yet), `xy_enable`. config.json: `user` has the section 12 values, plus `xy_stage`.
Post-run figure **R10_XY_stage** (was 12 in v7): (a) X, (b) Y — s*, s_cmd, stage position, travel 0/50.8, clamp lines, Turning shaded.

**Expected from the 10 frozen runs (offline, r_pen0 = [0 0], BUILD_REPORT.md V3):** the out leg is clamped < 1 % of
Line time on average. The back leg is clamped on average 18.5 % of Line time (max 37.6 %), in the first ~1 m after the
WP2 turn.

## 2. New selectors (`setup_run.m` section 11; section 9 for `line_guidance`)

| Selector | Values (default first) | One line |
|---|---|---|
| `U.line_guidance` | **`'traj'`** \| 'ilos' \| 'los' \| 'v2' | INS2v6 default: operator's time-based law |
| `U.turn_inv` | **`'consistent'`** \| 'legacy' | turn_ctrl inverse uses the SAME deadband as calc_pwm_v2 (A) |
| `U.turn_db_set` | **`'auto'`** \| 'v5_60_45_60_55' \| 'v3_80_85_40_35' \| 'wall_20261130' | the one deadband set [L fwd, L rev, R fwd, R rev] µs |
| `U.turn_dir180` | **`'shortest'`** \| 'cw' \| 'ccw' | direction of heading changes > 150° (B1) |
| `U.turn_track_fb` | **`'off'`** \| 'on' | stuck-track steps + centre-speed feedback in turn RUN (B2) |
| `U.turn_hold` | 'wp' (file value) \| 'off' \| 'start' \| **'wp2axis'** (new) | two-axis hold of the corner WP in Turning (B3) |
| `U.traj_ky_override` | **NaN** (= K_py 2) \| > 0 | Ky of 'traj' [rad/s/m] (C) |
| `U.traj_vref_override` | **NaN** (= v_max_run) \| 0 < v ≤ v_max_run | rabbit speed of 'traj' [m/s] (C) |

The watchdog **B4** is always on.

**(A) Deadband: one source of truth.**

Why the change was needed:

- On 2026-11-30 at 14:37, `Exp\3\params_internal.m` was edited by hand. The calc_pwm_v2 deadband changed from 80/85/40/35 to 60/45/60/55.
- The turn_ctrl inverse kept 630 / 62.5 / 57.5.
- So from run 143858 on, and in every INS2v5 run, the real turn differential was 1.079·tc_u − 15 µs instead of tc_u.

What INS2v6 does:

- `params_internal.m` holds three named sets.
- The chosen set feeds calc_pwm_v2 (both branches) and the turn_ctrl inverse.
- With `'consistent'` the defaults become k_u 680 and c 52.5 / 57.5, so the turn differential is exactly tc_u.
- `'auto'` keeps 60/45/60/55 for `turn_alloc 'v3'` and uses the measured `wall_20261130` set (100/55/125/70) for `'per_track'`.

**B1 `turn_dir180`.**

- Applies only when the heading change at turn entry is > 150°.
- `'cw'` / `'ccw'` force that direction. The error is followed unwrapped until |e| < 90°.
- Logged `turn_dir_id`: ±1 = natural direction (+ = CCW), ±2 = forced.
- The analysis found CW WP2 turns good 3/3, and the CCW ones stalled the right track uphill.

**B2 `turn_track_fb`.**

- Online estimate of the centre speed u_c (LS fit of the logged centre, 8 ZK samples ≤ 0.6 s, low-pass 0.1 s).
- Track speeds v_L,R = u_c ∓ ω·b/2, with b = `P.track_gauge`.
- **Stuck detector:**
  - The detector runs only in the turn RUN phase with |tc_u| ≥ 40 µs.
  - A track counts as stuck when its speed in the commanded direction stays < 15 mm/s for 0.3 s.
- **Response to a stuck track:**
  - Its offset rises by 20 µs at detection, then every 0.25 s.
  - Cap: min(200, 340 − |tc_u|) µs.
  - The other track is held at 60 µs.
  - Once the track has moved for 0.2 s, the offset decays at 200 µs/s.
- **Centre-speed feedback:** T_cm = 300·(v_ref − u_c), limited to ±40 µs, added to both tracks.
- With `'off'` everything is computed and logged (stuck flags = monitor) but the offsets are 0.

**B3 `turn_hold 'wp2axis'`** (needs `turn_track_fb 'on'`).

- Hold of the corner waypoint on both plane axes: v_des = 1.5·(WP − p)·(d − 5 mm)/d, limited to |v_des| ≤ 0.05 m/s.
- It is projected on the body axis: v_cmd ∈ [−0.05, +0.05] m/s.
- Reverse is allowed only here, in Turning.
- The centre-speed feedback of B2 tracks this hold speed.

**B4 turn watchdog (always on).**

- Trigger: Turning with PWM active for longer than `turn_timeout_s` = 25 s. Time with PWM held is not counted.
- Result: PWM neutral (latched), `ig_reason` 21, banner **TURN TIMEOUT: PWM neutral - Stop the model**.
- Longest turn in all logs so far: see BUILD.md.

**(C) 'traj' overrides.**

- NaN → Ky = K_py (2), v_ref = v_max_run.
- A value sets `P.traj.traj_ky` / `P.traj.traj_vref` only. K_py of the other laws is unchanged.
- Refused: values ≤ 0, inf, vref > v_max_run, an override with a law other than 'traj'.
- The banner line in the Command Window prints the effective values, marked `(override)`.
- `crab_ff_deg` default stays 0.

**Refused combinations:**

- `'wp2axis'` without `turn_track_fb 'on'`;
- `turn_track_fb 'on'` without `turn_ctrl_ver 2`, `turn_tuning 'v3'` and `control_sensors 'zk_only'`;
- `turn_dir180 'cw'/'ccw'` with `turn_ctrl_ver 1`;
- unknown values.

### Measure the track gauge b BEFORE `turn_track_fb 'on'`

`params_internal.m` has `m.track_gauge = 0.2886` (ASSUMED 2·k_w, not measured). With `turn_track_fb 'on'` and `m.track_gauge_measured = false`, setup_run prints a **red warning**.

1. Robot on the floor, power off.
2. Measure the distance between the track centre lines (middle of each track's contact width) at the front and at the rear, with a steel rule or calliper, to ±1 mm.
3. Use the mean in m: `m.track_gauge = <value>;`, then `m.track_gauge_measured = true;` with the date in the comment.

Sensitivity (T5): a b error of ±10 % changes the turn results only a little, see BUILD.md section 5. The detector thresholds (15 mm/s) are larger than the error that a ±10 % b error makes at the 10–15 °/s turn rate.

### Logs (schema 7)

New columns:

- `turn_dir_id`, `hold2_v_p1`, `hold2_v_p2`, `turn_dist_wp`;
- `est_v_L`, `est_v_R`, `u_centre`;
- `stuck_L`, `stuck_R`, `stuck_step_L`, `stuck_step_R`;
- `centre_fb_T`, `ttf_dL`, `ttf_dR`;
- `turn_timer`, `turn_timeout`;
- selector ids (`v6_model_ver` 6, `turn_inv_id`, `turn_db_set_id`, `turn_dir180_id`, `turn_track_fb_id`, `turn_hold_id_v6`, `traj_ky`, `traj_vref`, `turn_timeout_s`).

The turn PWM sent is still `pwm_left` / `pwm_right` (including the B2 offsets).

## 3. Robot test plan (operator supervised, CH6 kill ready)

Mission A, out-and-back: `U.WP = [0.2 1; 0.2 -1.5; 0.2 1];`. Settings are the same as the last INS2v5 runs otherwise: `turn_tuning 'v3'`, `turn_u_run_us`/`t_lead` as in the file, `turn_hold 'wp'`, `pacing_check 'warn'`, safety preset `'test'`. **Two runs per step, one change per step**; go to the next step only if both runs were safe.

| Step | Change from the previous step | Note |
|---|---|---|
| 1 | v6 defaults (`'traj'`, `turn_inv 'consistent'`, others off) | new reference; the turn differential is now exactly tc_u |
| 2 | `turn_dir180 = 'cw'` | WP2 turn goes CW (logged `turn_dir_id` −2) |
| 3 | `turn_track_fb = 'on'` | **only after b is measured** (section 2); keep `'cw'` only if step 2 was better |
| 4 | `turn_hold = 'wp2axis'` | |
| 5 | best set of steps 2–4 + `crab_ff_deg = 3.5` | |
| 6 | best set + `traj_ky_override = 8`, `traj_vref_override = 0.08` | |

What to watch:

- **Right-track stuck flag:** `stuck_R` in the WP2 turn. Steps 1–2 = monitor only.
  - How long is it set?
  - With step 3: `stuck_step_R` should rise and fall back once the track moves.
- **Distance to WP2 at turn exit:** `turn_dist_wp` at the last Turning row. The aim is < 20 mm; INS2v5 had ~30–50 mm.
- **Turn timer:** `turn_timer` < 25 s. A TURN TIMEOUT banner = PWM neutral: stop the model, then release CH6.
- **CH6 ready** the whole time.

Stop at once if any of these happens:

- a track reverses repeatedly;
- PWM stays at the cap (|pwm − 1500| ≈ 340 µs) for more than 2 s;
- the robot leaves the WP by > 0.1 m in the turn;
- weaving grows on the back leg;
- banner 20 or 21.

## 4. Offline tests (no robot)

INS2v7_XY: the build checks V1–V5 are in `TBH\00_admin\ins2v7_xy_build_20261201\` (scripts\b5…b10). The INS2v6 suite
below (`tests_ins2v6.m`, copied unchanged) tests the **Exp\5 INS2v6** model, not this one.

```matlab
cd(fullfile(E, '5_zk_only_ins2v6')); R = tests_ins2v6();      % T1 T2 T4 T6
R = tests_ins2v6({'T3'});                                      % bit-exact replays vs INS2v5 (~9 min)
R = tests_ins2v6({'T5'});                                      % closed-loop turn + back-leg simulation (~15 min)
```

Results: `00_admin\ins2v6_build_20261130\tables\`.

---

# Appendix B: 'traj' law (text of the INS2v5 HOWTO section 2; in INS2v6 'traj' is the default and Ky / v_ref can be overridden)


`setup_run.m` section 9: `U.line_guidance = 'traj';` (the value in the file stays `'v2'`, as in INS2v4). It needs `turn_tuning 'v3'`.

**What it does.** At Line entry of each segment a reference point (the "rabbit") starts at WP1 and moves toward WP2 at `traj_vref` (= `v_max_run`). Coordinates: p1 = height, p2 = horizontal (+ left), θ from p1 toward p2.

- d = min(v_ref·(t − t_Line_entry), |WP2 − WP1|); rabbit = WP1 + d·(cos θ_f, sin θ_f), θ_r = θ_f + crab_ff;
- [e_x; e_y; e_θ] = R(θ)·[x_r − x; y_r − y; θ_r − θ] (body frame; e_y + = rabbit on the robot's left);
- v = v_r·cos e_θ + K_x·sat(e_x, ±traj_ex_max) (v_r = v_ref until the rabbit reaches WP2, then 0);
- ω = K_y·e_y + K_θ·sin e_θ (no v_r coupling: the operator's "after" version).

ω then goes through the same path as the other laws (|ω| ≤ 45°/s, W = 0.1443·ω, PID3 on the ZK rate). v replaces the Line speed profile (V_MIN / A_ACC / K_px slow-down / approach cap are not used) and then goes through Saturation6 [0, v_max_run], vcmd_smoother and the speed loop. The waypoint switch is unchanged (dist_to_WP2 = remaining along-track distance; `wp_switch` 'fixed' and 'predicted' both work). The ILOS integral is not used.

**Parameters (INS2v5 text; INS2v6: traj_ky, traj_vref = effective values after the overrides)** (`params_internal.m`, `m.traj`):

| Name | Value | Meaning |
|---|---|---|
| `traj_kx` | = `K_px` = 0.8 1/s | along-track gain |
| `traj_ky` | = `K_py` = 2 rad/s/m | lateral gain (RAW `K_py`, no `k_ct_scale`) |
| `traj_kth` | = `K_ptheta` = 2.5 1/s | heading gain |
| `traj_vref` | = `v_max_run` (0.10 m/s) | rabbit speed |
| `traj_ex_max` | 0.05 m | e_x used in v is saturated (a lagging robot does not get a large speed command) |
| `traj_rabbit_lead_max` | inf (off) | rabbit frozen while it is more than this ahead of the robot's along-track position |

The gains are the SAME parameters as the other Line laws: editing `K_px / K_py / K_ptheta` changes all modes (`K_py` is also the v2 look-ahead, `1/(K_py·0.6)`). Gains ≤ 0 and `'traj'` with `turn_tuning 'v2'` are refused.
`crab_ff_deg` also acts in 'traj' (θ_r = θ_f + crab_ff, same sign as in v2/los/ilos).

**Logs** (schema **6**, `model_version 'v5'`): `traj_x_r`, `traj_y_r` (rabbit), `traj_ex`, `traj_ey` (signed), `traj_eth`, `traj_v_cmd`, `traj_omega_cmd` (law outputs before the Line saturations), `traj_lead` (rabbit ahead of the robot along the path), `guidance_id` (0 v2, 1 los, 2 ilos, 3 traj). They are Line-subsystem outputs: use them only where `mode_line = 1`. The reported cross-track stays `ct_hat` (path); `traj_ey` is relative to the rabbit. Post-run figure 11 (traj runs only): lead / e_x, e_y vs ct_hat, e_θ, law outputs.

**Cautions (read before the first 'traj' run).**

1. **Time-based reference.** The rabbit leaves WP1 at Line entry and keeps moving even if the robot is held back (wheel slip, a stall, PWM hold, a slow start). With `traj_vref = v_max_run` the robot cannot catch up (v is clipped at v_max_run), so a lag never shrinks; `traj_ex_max` only limits the speed command. Offline the lag settles at 55–80 mm (start-up ramp of vcmd_smoother + speed loop).
2. **The robot must start each leg at WP1.** The rabbit restarts at WP1 at Line entry of every segment. After the in-place turn the robot is wherever the turn left it (11-29: ~50 mm ICR drift); a robot behind WP1 starts with a lag.
3. **Steady offset with heading bias.** In steady state K_y·e_y = −K_θ·sin e_θ: any heading bias (crab −4°, slip) gives e_y ≈ (K_θ/K_y)·sin(bias) = 1.25 m·sin(bias) with the raw gains, about 90 mm for 4°. Offline (T5) the out-leg steady offset is −94 mm with crab_ff 0. Use `crab_ff_deg = +4.0` with 'traj' (offline: −21 mm out, +51 mm back).
4. With a lag L the heading offset also couples the lag into e_y (L·sin e_θ).
5. The T5 plant is not validated. The default gains are kept as the operator asked. Offline, K_y ≈ 8 with crab_ff +4 and traj_vref 0.08 was much better (BUILD.md, section 5). This needs a separate `traj_ky`, because `K_py` is shared with v2. Not applied.


# Appendix A: INS2v4 features (text of the INS2v4 HOWTO, sections 2–5, unchanged; folder references there mean the INS2v6 folder)

## A2. Selectors (`setup_run.m` section 10)

Change **one feature at a time** (section 5).

| Selector | Feature | Values | INS2v3 | INS2v4 default |
|---|---|---|---|---|
| `turn_alloc` | F1 PWM allocation | `'v3'`; `'per_track'` (per-track, per-direction breakaway + track gains, `params_internal.m`) | `'v3'` | `'v3'` |
| `turn_u_run_us` | F2 RUN level of in-place turns [µs] | 80–200 | 102 | 102 |
| `turn_t_lead_s` | F2 cut lead [s] | 0.05–0.40 | 0.10 | 0.10 |
| `turn_hold` | F3 position hold while turning | `'off'`; `'wp'` (corner waypoint); `'start'` (centre at turn entry) | `'off'` | `'off'` |
| `turn_kick` | F4 start of a turn | `'v3'` (KICK ramp to 280 µs); `'v4'` (< 25°: pulse train 220 µs/0.15 s, +20 µs per pulse that does not move, max 340 µs; larger turns: KICK at most 1.5 s at max, then the pulse train) | `'v3'` | `'v3'` |
| `crab_ff_deg` | F5 crab feed-forward on Line [deg] | −10…+10 | 0 | 0 |
| `wp_switch` | F6 waypoint switch | `'fixed'` (s_rem < 0.03 m); `'predicted'` (s_rem < max(0.01 m, u·0.44 s)) | `'fixed'` | `'fixed'` |
| `v_approach_cap` | F6 Line speed cap in the last 0.15 m [m/s] | ≥ 0.02, ≤ `v_max_run`, or `inf` (off) | `inf` | `inf` |
| `pacing_check` | F7 real-time pacing | `'off'`; `'warn'` (r < 0.9 for 2 s: orange banner 19); `'stop'` (also r < 0.8 for 2 s: PWM neutral, red banner 20, reason 20, latched) | `'off'` | **`'stop'`** |

Other INS2v4 defaults (G3):

- `line_guidance 'ilos'`, `pf_pred_hold false`, `use_pos_filter 1`;
- `control_sensors 'zk_only'`, `zk_mode 2`, `heading_src 'zk'`, `zk_heading_method 'body_z'`, `zk_heading_init 'zk_abs'`;
- `turn_tuning 'v3'`;
- `tag_offset [0.15 0]`: lateral 0, because the tag is on the centreline (operator, 11-29). The forward 0.15 m is still to be confirmed with a ruler.

The 11-29 runs logged `tag_offset [0.15 0.08]`.

**Combinations that are refused** (the Run stops with a list; nothing is sent; offline test T6):

- `turn_hold`, `turn_kick 'v4'`, `per_track`, `turn_u_run_us ≠ 102` or `turn_t_lead_s ≠ 0.10` need `turn_ctrl_ver 2`.
- `turn_hold` also needs `turn_tuning 'v3'`.
- Out-of-range values and unknown texts are refused.

**INS2v3 behaviour exactly:**

```matlab
U.turn_alloc = 'v3'; U.turn_u_run_us = 102; U.turn_t_lead_s = 0.10; U.turn_hold = 'off'; U.turn_kick = 'v3';
U.crab_ff_deg = 0; U.wp_switch = 'fixed'; U.v_approach_cap = inf; U.pacing_check = 'off';
```

`pacing_check` does not change any control signal while r stays above 0.8. `'stop'` is therefore safe to keep for an INS2v3-equivalent run.

## A3. Banners and logs

- New banners:
  - 19 = orange "READY | REAL-TIME PACING (model slower than wall time)": warning only.
  - 20 = red "REAL-TIME PACING STOP: PWM neutral - Stop the model": latched. Stop the model (Stop BEFORE releasing CH6), then Run again.
- F8 fix: in `zk_only` with Xsens missing, the banner is 17 XSENS MISSING, not the meaningless HEADING WARNING (16).
- Logs (`logs\YYYYMMDD_HHMMSS\`, `config.json` log schema **5**, `model_version 'v4'`). New columns:
  - Line: `psi_d`, `sig_ei`, `s_rem`, `d_sw`;
  - turn control: `tc_cut`, `tc_cut_thr`, `tc_pulse_lvl`, `tc_kick_t`, `pid3_out`, `turn_hold_v`;
  - pacing: `pace_r`, `pace_warn`, `pace_stop`;
  - selectors: `v4_ids` (9 columns).
- New post-run figure 10: ψ and ψ_d, heading error, PID3/turn W, pacing ratio.

## A4. Measurements BEFORE the first INS2v4 run

| # | What | How | Where it goes |
|---|---|---|---|
| M1 | Breakaway per track and direction (needed for F1 `per_track`) | Robot on the wall, MANUAL, one track at a time: raise the PWM offset slowly until the track moves (left fwd, left rev, right fwd, right rev). Repeat 3×, use the median | `params_internal.m` `m.pwm.db_L_fwd / db_L_rev / db_R_fwd / db_R_rev` (now PLACEHOLDER 60/45/60/55 µs). Back up the file first |
| M2 | Track gains (F1) | Straight leg at constant command: if the robot curves although both tracks get the same excess command, set gain_L / gain_R so that the slower track gets more | `m.pwm.gain_L / gain_R` (now 1.0) |
| M3 | Tag forward offset | Ruler: tag centre to the robot centre along the body axis | `setup_run.m` `U.tag_offset = [fwd 0]` |
| M4 | Pacing of the PC | First Run with `pacing_check 'warn'`, robot DISARMED, 60 s: `pace_r` (figure diag_D2_Pacing in v8) must stay > 0.95. If not, close other MATLAB figures/apps first | — |
| M5 | Crab angle | From the baseline run (step 1): track direction − ψ on the long legs (11-29: −4.0°, out −5.2°, back −2.8°) | value for `crab_ff_deg` = −crab |

## A5. Robot test plan (one change per step; keep every other selector at its INS2v3 value)

Mission A (out-and-back, the 11-29 reference): `U.WP = [0.2 1; 0.2 -1.5; 0.2 1];`
Mission B (one long leg with start offset): `U.WP = [0.25 0.35; 0.30 0.35; 0.30 -1.45];`
Mission C (rectangle): `U.WP = [0 0.3; 0.6 0.3; 0.6 -1.5; 0 -1.5; 0 0.3];`

1. **Baseline.** INS2v3 values, `pacing_check 'stop'`, mission A.
   - Expect the same behaviour as INS2v3 (11-29 ilos).
   - Check `pace_r` > 0.9 throughout. Do M4 and M5.
2. **F5 crab** `crab_ff_deg = +4.0`, mission A then B.
   - Expect a smaller steady offset and a smaller `sig_ei`.
   - Offline (T4 kinematic leg, crab −4°): e_ss 9.9 → 0.0 mm (ilos), 17.5 → 0.0 mm (los), 28.9 → 0.3 mm (v2).
   - If the offset doubles, the sign is wrong: stop and use −4.
3. **F2 lead** `turn_t_lead_s = 0.15` with `turn_u_run_us = 102`, mission A.
   - Expect turn end errors ≤ 1° (INS2v3 0.10 s: mean overshoot 1.24°).
   - Then `turn_u_run_us = 140` with `turn_t_lead_s = 0.20`: faster turns (offline 180° turn 10.7 → 8.4 s).
4. **F3 hold** `turn_hold = 'wp'`, mission A, then C.
   - Expect a smaller centre drift during turns (hold speed ≤ 0.03 m/s, along the body axis only).
5. **F1 allocation** `turn_alloc = 'per_track'` (after M1, M2), mission C.
   - Expect symmetric CCW/CW turn rates and less curving on straight starts.
6. **F4 start** `turn_kick = 'v4'`. Use a mission with a small turn first, e.g. `U.WP = [0.2 1; 0.25 -0.5; 0.2 1];` (about 2° corner + 180°).
   - Expect the first turn to start within about 1–2 s, not after 6–10 s of 280 µs.
7. **F6 switch** `wp_switch = 'predicted'` (optionally `v_approach_cap = 0.05`), mission C.
   - Expect corner overshoot (arrive past the WP) < 10 mm.
   - Last, **combined**: the settings that passed in steps 2–7, mission C.

Stop (CH6, then Stop BEFORE releasing CH6) if any of these happens:

- weaving with growing amplitude;
- a turn reversing more than twice;
- the robot sliding down during a hold;
- banner 20.

