# CHANGES_v9: INS2v9 vs INS2v8 (2026-12-07)

Source: copy of `Exp\7_zk_only_ins2v8_simple` (v8 unchanged: 61-file SHA-256 manifest checked after the build).
Build report and proofs: `TBH\00_admin\ins2v9_build_20261207\BUILD_REPORT.md`.

## Purpose
Owner request 2026-12-07: the XY stage must not move on Start -> WP1. In v8 the stage is active in every Line_Tracking
leg (`mode(3) > 0.5`), including Start -> WP1.

## Changes (the only ones)
| Where | Change |
|---|---|
| `setup_run.m` section 8 | new `U.xy_first_wp = 2` (integer 1 ... 20; 1 = INS2v8 behaviour); validation; summary line `pen from target WP`; path guard blocks Exp\7 too; header / messages v9 |
| `params_internal.m` | `m.xy.first_wp = U.xy_first_wp`; `cfg.model_name` v9, `cfg.model_version = 'v9'`; messages v9 |
| Model `XY_PenCtrl/sel_xy` | + output `Mission_Chart_bus.wp_idx` |
| Model `XY_PenCtrl/xy_pen_ctrl` (MATLAB Function) | + input `wp_idx` (port 8); `md = mode; if wp_idx < ins2v2.xy.first_wp, md(3) = 0; end` before `xy_pen_ctrl_step_v7` -> on those Line legs s* = stage centre, then the same clamp + rate limit |
| Model InitFcn | path guard: v9 model name, Exp\7 blocked |
| `HOWTO_RUN.md` | v9 header, section 1 (switching v8 / v9), pen node `skip_lines:=0` |

Unchanged: `xy_pen_ctrl_step_v7.m`, every robot-control block and parameter, log schema 8 (222 columns), figures.
Note (CLAUDE.md "selectors default to the previous version bit-exact"): the default is 2, not 1, because this is the
owner's explicit request; `xy_first_wp = 1` restores v8.

## Effect
- Start -> WP1: `/stage/target_pos` = `xy_stage_c` exactly (25.4, 25.4 mm) for the whole leg.
- WP1 -> WP2 and later: identical to v8 (the stage already returned to the centre in the WP1 turn in all 8 replays).
- **Pen node:** `pen_logic_node.py -p sim_version:=v9` (see BUILD_REPORT section 4); `setup_run` prints the TP line
  (added 2026-12-07, summary print only).
