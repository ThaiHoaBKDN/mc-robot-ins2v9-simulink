# HOWTO_RUN: INS2v2 model (ZeroKey INSMODE 2 + Xsens)

Model: `Tracked_UGV_ZeroKey_XsensIMU_INS2v2_261127.slx` (2026-11-27). It is a tidy copy of the INS2 model with the same control behaviour (offline equivalence check: `TBH\00_admin\ins2v2_20261127\K_TIDY.md`).
**You edit one file: `setup_run.m`.** Everything else is internal.

## 0. Before you start

- NUC: `~/tbh_mc` bridges running (`arduino_bridge.py`, `zerokey_bridge.py`), `ROS_DOMAIN_ID=63` on both machines. ZeroKey gateway INSMODE = the value of `zk_mode` in `setup_run.m` (2 by default; see section 8). The Run stops with "ZK MODE MISMATCH" if they differ.
- RC: CH5 = MANUAL / AUTO, CH6 = kill. Keep the RC in your hand the whole run.
- Only one model may run at a time (INS0, INS2 and INS2v2 all publish `/motor_pwm`).

## 1. Open the model

```matlab
cd('<path-to-project>\Exp\1_zerokey_xsens_imu')
setenv('ROS_DOMAIN_ID', '63')
open_system('Tracked_UGV_ZeroKey_XsensIMU_INS2v2_261127')
```

Always `cd` into this folder first: `setup_run.m` and the helpers must be found here, and `slprj\` is written here.
The folder `dash_v2\` holds the banner images of the status panel. Do not delete it.

## 2. Edit `setup_run.m`, then save

| Section | What you set | Default |
|---|---|---|
| 1 `note` | free text, saved in the log | `'INS2v2 run'` |
| 2 `WP` | waypoints `[z x]` in m, driving order, row 1 = start, 2 to 20 rows. z = height (+ up), x = horizontal (+ LEFT when you face the wall) | 5 rows of 2026-11-27 |
| 3 `use_pos_filter` | 0 = gated raw ZeroKey, 1 = PF_filter (p_hat) | 1 |
| 4 `tag_offset` | `[fwd left]` in m, tag relative to the robot centre. With an offset, WP are robot-centre positions: place the robot CENTRE at WP1 | `[0 0]` (off) |
| 5 `v_max_run`, `turn_ctrl_ver` | speed limit (m/s, ≤ 0.20); turn controller 1 = PID3, 2 = v2 (kick / run / pulse / hold) | 0.10, 2 |
| 6 `safety_preset` | `'test'` (operator-supervised; position faults only warn) or `'full'` (all position checks stop the robot) | `'test'` |
| 7 `live_plots`, `dash_rate_hz` | `'off'` = no live figure (plots after the run); `'timer'` = live trajectory / velocity figure at `dash_rate_hz` | `'off'`, 2 Hz |
| 8 sources | `zk_mode` 2 / 0 (= gateway INSMODE); `heading_src` `'xsens'` / `'zk'` (`'zk'` needs zk_mode 2); `zk_heading_init` `'xsens_at_arm'` / `'facing_up'`; `theta_ref_mode` `'psi0_start'` / `'gravity'`; `pf_pred` `'auto'` / `'zk_vel'` / `'cmd_along_heading'` (auto = zk_vel for mode 2, cmd_along_heading for mode 0). Non-selected sources are still computed and logged | 2, `'xsens'`, `'xsens_at_arm'`, `'psi0_start'`, `'auto'` |

Gains, filter constants and thresholds are in `params_internal.m`. Do not edit it for normal runs. No other file sets model parameters: `ins2_params.m`, `posfilt_params.m`, the waypoint file and workspace variables are NOT read by INS2v2.

## 3. Place the robot and press Run

1. Robot on the wall, **facing up (toward the ceiling)**: the heading reference psi = 0 is taken at the first IMU sample after Run. Place it near WP1 (the robot centre if `tag_offset` is set). The robot drives to WP1 first.
2. CH5 = MANUAL.
3. Press **Run**. The Command Window prints the summary table (model, waypoints, position source, tag offset, preset, turn_ctrl_ver, speed).
   - If a value in `setup_run.m` is wrong, the Run stops with a message that lists each error. Nothing is sent to the robot. Fix the value, save, and press Run again.
   - With preset `test`, a red line reminds you that position faults only warn.

## 4. Checks before going AUTO (LIVE STATUS panel at the top of the model)

| Check | Expected |
|---|---|
| STATUS banner | green **READY** (orange = wait, red = FAULT / ZK_STALE, blue = DISARMED / MISSION DONE) |
| `dash_imu_rate`, `dash_zk_rate` | about 16–19 msg/s each (`dash_zk_rate` about 9–10 msg/s with zk_mode 0) |
| STATUS banner orange **HEADING WARNING** | Xsens and ZK heading differ by > 10° (preset `full`: red FAULT, PWM neutral). Check the robot heading before AUTO |
| `dash_imu_age`, `dash_zk_age` | < 0.5 s (99 = no message yet) |
| `dash_pos_src` | the value you set (0 raw ZK, 1 PF) |
| `dash_psi_deg` | about 0; rotate the robot a little with the RC: psi must change (+ = counter-clockwise seen from the front) |
| `dash_mode_id`, `dash_wp_index` | 0 (Wait_Ready), 1 |
| ARMED lamp | green (each Run starts ARMED; the ARM switch = DISARM backup) |

- NOT READY for more than 5 s: MATLAB receives no messages (known ROS 2 issue). Stop, close MATLAB completely, reopen it, then Run again.
- All OK: CH5 = AUTO. The robot drives to WP1, then follows WP1 → WP2 → … and stops after the last row (mission done, PWM neutral, the model stops 2 s later).

## 5. Stop / kill

- CH6 = kill. **After a kill, press Stop in the model BEFORE you release CH6.** While the model is running, the controllers keep integrating, and DISARM only holds the PWM at neutral. A new Run resets all states.
- Clicking the ARM switch = DISARM: PWM is neutral immediately. The Chart is not reset.

## 6. Where the logs and plots go

At Stop, `on_sim_stop_v2` saves `logs\YYYYMMDD_HHMMSS\`:

| File | Content |
|---|---|
| `run.csv`, `fields.csv`, `run.mat` | all channels at 100 Hz (column list in `fields.csv`) |
| `config.json` | the configuration resolved at the InitFcn of this Run: your `setup_run.m` values, every model parameter, the preset, the waypoints, ZK events, run status, sim/wall ratio, file hashes |
| `setup_run_copy.m` | the exact `setup_run.m` used for this Run |
| `plots\*.png` | the post-run figures (also shown on screen) |
| `live_figure.png` | only with `live_plots = 'timer'` |

To redraw the figures later: `plot_final_results_ins2_v2('logs\YYYYMMDD_HHMMSS')`. The waypoints and settings come from that run's `config.json` (never typed in a script).
A log is written only for a real Run of this model. An Update Diagram or compile never writes a log.

## 7. Common changes

- **Safety preset:** `U.safety_preset = 'full';` (gate_stop 1, stale_T 0.5 s, reacq_hold 1.0 s, side_band_fault true, reacq_fault_max 0.20 m).
- **Position source:** `U.use_pos_filter = 0;` (gated raw ZeroKey) or `1` (PF_filter).
- **Turn controller:** `U.turn_ctrl_ver = 1;` (PID3, old) or `2` (v2).
- **Live figure:** `U.live_plots = 'timer'; U.dash_rate_hz = 2;` (0.5 to 5 Hz). The figure is drawn by a MATLAB timer, outside the simulation loop. The status panel always works, even with `'off'`.
- **Tag offset:** `U.tag_offset = [0.11 0.09];` (example). The waypoints are then robot-centre positions; teach / measure them for the centre.

## 8. The three planned runs (sources)

Change only the lines below in section 8 of `setup_run.m` (other lines at their defaults), set the gateway INSMODE first, then follow sections 3–5.

| Run | Purpose | Gateway INSMODE | `setup_run.m` lines |
|---|---|---|---|
| 1 | baseline: ZK INSMODE 2 position + Xsens heading (= previous INS2v2) | **2** | `U.zk_mode = 2;` `U.heading_src = 'xsens';` `U.pf_pred = 'auto';` |
| 2 | ZK INSMODE 0 position (~12–13 Hz on 18 Nov, no orientation) + Xsens heading; velocity = filtered dpos/dt (vdp), PF predicts with vdp (`zk_vel`, the default since 2026-11-28) | **0** | `U.zk_mode = 0;` `U.heading_src = 'xsens';` `U.pf_pred = 'zk_vel';` (`'auto'` gives the same) |
| 3 | ZK INSMODE 2 position + ZK heading (aligned once to Xsens at ARM); Xsens heading logged for comparison | **2** | `U.zk_mode = 2;` `U.heading_src = 'zk';` `U.zk_heading_init = 'xsens_at_arm';` `U.pf_pred = 'auto';` |

- In all three runs keep `U.theta_ref_mode = 'psi0_start';` (robot facing up at Run). The gravity heading is logged anyway (`theta_xs_grav`).
- Run 2 uses the 0.06 m step gate and no ZK attitude warning (set automatically by `zk_mode = 0`). The wall-side band [0, 0.4] m is still checked.
- Run 2, **before ARM: check wall-side y in [0, 0.4] m** (the Run summary prints this reminder for zk_mode 0). ZK y on the NUC: `ros2 topic echo /zerokey/position`. With the old anchor layout the 18 Nov runs gave the mirror solution y = 2.27–2.56 m: every sample is then rejected and the banner stays NOT READY (ZK).
- Run 2 PF prediction: `zk_vel` = the filtered dpos/dt of the ZK position (INSMODE 0 has no usable velocity). Replay of the 18 Nov INSMODE 0 runs: innovation p95 56–66 mm, 0 PF rejects, vs 89–261 mm and up to 234 rejects with `cmd_along_heading`, which misses the slide in the turns (`TBH\00_admin\ins2v2_20261127\replay_1118\M_REPLAY_1118.md`). `cmd_along_heading` is still accepted if set explicitly.
- Run 3: the heading watchdog compares ZK and Xsens (> 10° → HEADING WARNING with preset `test`). The turn controller uses the ZK yaw rate with a 0.10 s longer cut lead.
- `heading_src = 'zk'` with `zk_mode = 0` is refused by `setup_run.m` (INSMODE 0 has no orientation).

## 9. Going back to the INS2 model

The INS2 model is unchanged: `Tracked_UGV_ZeroKey_XsensIMU_INS2_261127.slx` with `ins2_params.m` and `waypoints_INS2_20261127.m` (InitFcn `posfilt_params; ins2_params;`). Close INS2v2, open the INS2 model, edit `ins2_params.m` / the waypoint file as before, then Run. The two models share no parameter file. Edits to `setup_run.m` do not affect INS2, and edits to `ins2_params.m` do not affect INS2v2.
