# CHANGES_v7: INS2v7_XY vs frozen INS2v6 (2026-12-01)

- **Source:** `00_admin\ins2v6_freeze_20261201\snapshot\` (copied, not from Exp\5).
- **Model:** `Tracked_UGV_ZeroKey_INS2v6_ZKonly_261130.slx` → `Tracked_UGV_ZeroKey_INS2v7_XY_20261201.slx`. The model was saved under the new name with `save_system`, and the copied v6 `.slx`/`.slxc` were deleted from this folder.
- **Build:** `00_admin\ins2v7_xy_build_20261201\` (scripts `b1`–`b11`, `BUILD_REPORT.md`).
- **Robot control:** unchanged. The V2 checks found no block, connection, MATLAB Function code, Stateflow or config-set difference outside the items below.
- **Helper files:** they keep their `_v6` names (`on_sim_start_v6`, `save_run_log_v6`, `runlog_fields_v6`, …). The model callbacks still call them by these names.

## Model (block paths relative to the model root)

| # | Where | Change |
|---|---|---|
| M1 | model `InitFcn` | Path guard: the model-name check is now the v7 name. `Exp\5_zk_only_ins2v6` on the path, or as the current folder, now stops the Run. Error id/text: `INS2v7:path`, "cd to Exp\6_zk_only_ins2v7_xy … remove Exp\1 … Exp\5". |
| M2 | `STATUS banner` (States.Image) | The 22 PNG paths now point to `Exp\6_zk_only_ins2v7_xy\dash_v6\` instead of `Exp\5_zk_only_ins2v6\dash_v6\`. The files are identical copies. |
| M3 | `XY_PenCtrl` (new subsystem, root) | `sel_xy` (Bus Selector: `ZK_Input_PF_bus.p1_tag, p2_tag, yaw`, `Mission_Chart_bus.mode, WP1, WP2`, `ROS_IO_bus.stage_pos_new`) → `xy_pen_ctrl` (MATLAB Function, parameter `ins2v2`, calls `xy_pen_ctrl_step_v7.m`, persistent `s_last`, initialised to the stage centre). Outputs: `s_star`, `s_cmd`, `xy_clamped`, `stage_pos_age`. Message path: `xy_msg_blank` (copy of `PWM_Out/pwm_msg_blank`, geometry_msgs/Point) → `xy_msg_fill` (Bus Assignment: x, y = `s_cmd` via `s_cmd_demux`) → `xy_rate_20Hz` (copy of `PWM_Out/rate_20Hz`, 0.05 s). `xy_enable_const` = `ins2v2.xy.enable`. `BC_xy` → `XY_PenCtrl_bus` = {s_star, s_cmd, xy_clamped, stage_pos_age, xy_enable, xy_msg}. Annotation added. |
| M4 | `SYS_BUS` | Inputs 8 → 9. Input 9 = `XY_PenCtrl_bus`. `XY_PenCtrl` input = SYS_BUS, connected like the other subsystems. |
| M5 | `ROS_IO/sub_stage_pos` (new) | Copy of `sub_zk_position`, topic `/stage/pos`, geometry_msgs/PointStamped. QoS: keep last 10, reliable, volatile. |
| M6 | `ROS_IO/sel_stage_pos`, `SS_stage_pos_x`, `SS_stage_pos_y`, `dtc_stage_pos_new` (new) | `point.x`, `point.y` → `stage_pos_x`, `stage_pos_y`. IsNew → double → `stage_pos_new`. |
| M7 | `ROS_IO/BC_ros` | Inputs 29 → 32. New inputs 30–32: `stage_pos_x`, `stage_pos_y`, `stage_pos_new`. Inputs 1–29 unchanged. |
| M8 | `ROS_IO/sel_sys_xy`, `ROS_IO/pub_stage_target_en` (Enabled Subsystem, contains `pub_stage_target`), `ROS_IO/xy_enable_pub` (new) | Publish `/stage/target_pos`, geometry_msgs/Point. QoS is the same as `/motor_pwm`: keep last 1, reliable, volatile. The input is `XY_PenCtrl_bus.xy_msg` at 20 Hz. Enable = Constant `ins2v2.xy.enable`, sample time 0.05 s. Annotation added. |
| M9 | `Logging/sel_sys_xy`, `BS_xy_log`, `BS_stage_log` (new); `Logging/RL_Mux` | `RL_Mux` inputs 180 → 188. New inputs 181–188: s_star, s_cmd, xy_clamped, stage_pos_x, stage_pos_y, stage_pos_new, stage_pos_age, xy_enable. This adds 10 columns, so run.csv has 222 columns. |

Bus Selector `InputSignals` values are read-only caches. They show the longer ROS_IO_bus after a compile; this is not a setting change.

## Files

| File | Change |
|---|---|
| `setup_run.m` | Header (model, folder). New **section 12 "XY stage"**: `xy_enable`, `r_pen0`, `xy_stage_c`, `xy_lim`, `xy_rate`. Validation of these values, with `v7_defaults` filling any missing value with the v6 behaviour. Summary line "v7 XY stage" and a reminder to start T5 (stage node) when xy_enable = 1. `path_guard` rejects `Exp\5_zk_only_ins2v6`; its messages are now v7. |
| `params_internal.m` | Header. `model_name` = v7 name. `model_version` = `'v7_xy'`. Defaults for the 5 XY settings. New `m.xy` (enable, r_pen0, c, lim, rate, Ts 0.01) and `cfg.xy`. Every other field is identical to v6 (V2c). |
| `save_run_log_v6.m` | `log_schema_version` 7 → **8**. New config.json section `xy_stage`; `user` already holds the section 12 values. `provenance` also hashes `xy_pen_ctrl_step_v7.m`. |
| `runlog_fields_v6.m` | 8 new rows (10 columns): `s_star`, `s_cmd`, `xy_clamped`, `stage_pos_x`, `stage_pos_y`, `stage_pos_new`, `stage_pos_age`, `xy_enable`. fields.csv is written from these rows. |
| `plot_final_results_v6.m` | New figure **"12. XY stage"**: (a) Y, (b) X. It shows s*, s_cmd and stage_pos vs time, the travel lines (0 / 50.8 mm), the clamp lines, and Turning shaded. Every element is in the legend. The figure is saved at 600 dpi; the other figures stay at 150 dpi. 2026-12-01 (later): estimated **pen path** p_pen = p_tag + R(psi)(r_pen0 − tag_offset + (stage_pos − xy_stage_c)/1000), p_tag from p_ctr, s_cmd used (and marked) before the first /stage/pos. It is drawn in figure 1 (Line solid, other modes dotted). New figure **"13. Pen cross-track"**: (a) pen, (b) centre cross-track to the current WP segment on the same limits, ±5 mm lines, Turning shaded, per-leg RMS in the legend and console; 600 dpi. Optional 3rd argument `opts.stage_label`. Backup: `backup\plot_final_results_v6_20261201_203327.m`. |
| `on_sim_start_v6.m`, `on_sim_stop_v6.m` | Header comment only (model name). |
| `xy_pen_ctrl_step_v7.m` | **New.** The stage-target maths used by the block and by the offline unit test. |
| `HOWTO_RUN.md` | v7 header, section 1 (switching v6/v7, path guard with Exp\5), new section **1a** (XY stage, NUC T5 stage node, start order, logs, expected clamping), note in section 4. |
| `CHANGES_v7.md` | New (this file). |
| `backup\` | Copies of the v6 files before editing (`*_v6copy_20261201_192304.*`) and the built model (`…_20261201_192712_build.slx`). |
| `slprj\`, `.slxc` | Compile cache from V1 (regenerable). |
| Unchanged copies | `tests_ins2v6.m` (it is the INS2v6 suite: it tests Exp\5 and is not adapted), `runlog_columns_v6.m`, `zk_events_v6.m`, `dash_timer_v6.m`, `pacing_clock_v6.m`, `zk_pos_filter_*_v6.m`, `+bus_conv_fcns\` (Point and PointStamped conversions were already present), `HOWTO_RUN_INS2v2_copy.md`, `dash_v6\`. |
