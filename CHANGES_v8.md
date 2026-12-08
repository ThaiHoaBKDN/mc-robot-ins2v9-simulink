# CHANGES_v8: INS2v8 vs INS2v7_XY (2026-12-04)

Source: `Exp\6_zk_only_ins2v7_xy` (unchanged; 93/93 files same SHA-256 after the build). Build: `00_admin\ins2v8_build_20261204\`.
Reference: run 20261202_094904 (pf 43, best valid XY-on run). Result: controller output **bit-exact** to v7 on the 8 pf-43 v7 runs.

## Selectors fixed (value of 094904); the other branches are deleted
| Setting | Fixed value | Removed |
|---|---|---|
| zk_mode | 2 | INSMODE 0 path (`zk_vel_src`, `zk_mode_check`, gate/att params) |
| control_sensors | zk_only | zk_xsens (`heading_src`, `input_guard`, `dash_status`) |
| heading_src / theta_ref_mode | zk / psi0_start | Xsens heading as control heading |
| zk_heading_method | body_z | world_axis as control heading (`th_zk_wd`, `zk_dpsi`, `zk_ddiff` still logged; `ZK_att` unchanged) |
| zk_heading_init | zk_abs | xsens_at_arm, facing_up |
| pf_pred / pf_pred_hold | zk_vel / true | cmd_along_heading, hold off |
| line_guidance | traj | v2, los, ilos (rabbit freeze removed; inf in 094904) |
| wp_switch / v_approach_cap | fixed / (no effect in traj) | predicted, approach cap |
| turn_ctrl_ver / turn_kick / turn_tuning | 2 / v3 / v3 | PID3-only turn, small-angle pulse train (SPULSE/SWAIT), v2 tuning |
| turn_alloc / turn_db_set / turn_inv | v3 / v5_60_45_60_55 / consistent | per_track, other deadband sets, legacy inverse |
| turn_hold / turn_dir180 | wp / cw | off, start, wp2axis / shortest, ccw |
| turn_track_fb | off | 'on' compensation (monitor + 25 s watchdog kept) |
| traj_ky_override / traj_vref_override | NaN | overrides |
| pacing_check | warn (or stop) | 'off' |

Kept as settings: WP, use_pos_filter 0/1 (restored 2026-12-04, owner), tag_offset, v_max_run, safety_preset test/full, turn_u_run_us, turn_t_lead_s, crab_ff_deg,
live_plots off/timer + dash_rate_hz (restored 2026-12-04, owner), pacing_check warn/stop, xy_enable 0/1, r_pen0, xy_stage_c, xy_lim, xy_rate.

## Files
- 14 MATLAB Function blocks rewritten (code in `00_admin\ins2v8_build_20261204\v8code\`): Line_Tracking_ModeTBH,
  Turning_Straight_Mode, vcmd_smoother, speed_controller, turn_track_fb, turn_ctrl, calc_pwm_v2, heading_src, pf_vel_src,
  zk_mode_check, zk_vel_src, input_guard, pacing_check, dash_status. Ports unchanged.
- `setup_run.m`: 8 sections; fixed selectors listed in the header; path guard blocks Exp\1 ... Exp\6.
- `params_internal.m`: fixed values; `cfg.model` (ins2v2) **isequaln** to v7 with the 094904 settings (all 8 runs);
  fixed selectors written into `cfg.user` / `cfg.sources` (config.json unchanged in meaning); another value -> error.
- Model InitFcn path guard: v8 model name, Exp\6 blocked.
- `on_sim_start_v6.m`, `on_sim_stop_v6.m`, `save_run_log_v6.m`, `dash_timer_v6.m`: identical to INS2v7_XY (live figure kept;
  restored 2026-12-04 after a first removal). `tests_ins2v6.m` moved to `backup\removed_in_v8\`.
- Post-run plots: `plot_final_results_v6.m` draws p_hat / ct_hat / figure 9 only when use_pos_filter = 1 (raw only otherwise);
  `plot_zk_pf_v7.m` idem; new `plot_heading_v8.m` = figure 15 (ZK, Xsens and reference heading + errors + ZK - Xsens).
- Readability: 90 unnamed signal lines named after their source port (MATLAB Function output / Inport / `<topic>_isnew|_msg`);
  every diagonal line segment removed (XY_PenCtrl and pub_stage_target_en full layout, 6 other scopes incremental).
- Readability (2026-12-04, second pass): 69 long / crossing lines replaced by LOCAL Goto/From pairs (root SYS_BUS,
  ZK_Input_PF, Mission_Chart, Turn_Control; tag = signal name, line names kept so bus element names are unchanged; no
  overlapping blocks); 62 Inport/Outport names with units in the 4 mode subsystems (`x = p1 [m]`, `omega_cmd = k_w*omega [m/s]`);
  one IN / DOES / OUT note per top-level subsystem and new root notes; `SIGNALS.md` (all 188 logged signals: column, unit,
  bus, source block). Each step replayed bit-exact (8 pf-43 runs + use_pos_filter 0).

- Post-run figures, IEEE rewrite (2026-12-04/05, owner approved 2026-12-05; task `00_admin\v8_plots_ieee_20261204\`):
  `plot_final_results_v6.m` rewritten (same signature, reads only config.json + run.csv, no base-workspace writes), new set
  R1-R11 + diag_D1/D2 with `plots\CAPTIONS.md` (list in HOWTO_RUN.md). R2 trajectory with vertical zoom and cross-track zoom
  per leg (Start->WP1 omitted), R3/R11 zoom +-5 / +-1.5 mm, R4 without Start->WP1, R5 heading with Line error zoom,
  R6 omega in rad/s (log w = k_w*omega), raw ZeroKey drawn as light purple dots. `error_stats_pen_centre.csv`: column
  `within_1p5mm_pct` (+-1.5 mm). `plot_heading_v8.m` 4 panels; `plot_zk_pf_v7.m` raw dots + v8 segment colours.
  Old v7 figures 5, 8, 10 merged into R8 / R1 / R5 + D2. Plot code only: model and logs unchanged.

## Not changed
Log columns (222, same names and meaning), ROS topics and rates, all gains / filters / thresholds, ZK gate, PF, ZK_att,
Mission chart, XY_PenCtrl logic, Xsens subscription and logging.
