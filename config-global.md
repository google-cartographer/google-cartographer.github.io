---
title: Map builder and pose graph
parent: Configuration
nav_order: 3
---

# Map builder and pose graph options
{: .no_toc }

Options for global SLAM, threads and localization. Defaults come from the core library's `configuration_files/map_builder.lua`, `trajectory_builder.lua` and `pose_graph.lua`. Unless marked optional, a key is required, but including those files sets them all.

1. TOC
{:toc}

## Map builder

Prefix: `MAP_BUILDER.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `use_trajectory_builder_2d` | bool | `false` | Do SLAM in 2D. |
| `use_trajectory_builder_3d` | bool | `false` | Do SLAM in 3D. Exactly one of the two must be `true`, or the node aborts. |
| `num_background_threads` | int | `4` | Threads for loop closure and optimization. Must be greater than 0. |
| `collate_by_trajectory` | bool | `false` | Sort sensor data separately for each trajectory, so that one stalled trajectory cannot hold up the others. |

`MAP_BUILDER.pose_graph` is the `POSE_GRAPH` table described below.

## Trajectory builder

Prefix: `TRAJECTORY_BUILDER.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `collate_fixed_frame` | bool | `true` | Process GPS data in time order with the other sensors. If true, SLAM waits for `fix` messages. |
| `collate_landmarks` | bool | `false` | The same for landmarks. Leave it off if landmarks are seen only occasionally, or SLAM stalls between sightings. |
| `pure_localization_trimmer.max_submaps_to_keep` | int | not set (optional) | Enables [pure localization](localization.md). Keeps only this many of the newest submaps. Must be at least 2. |
| `pose_graph_odometry_motion_filter.max_time_seconds` | double | not set (optional) | Thins out odometry before it enters the pose graph, which speeds up optimization with high-rate odometry. If you define `pose_graph_odometry_motion_filter`, set all three keys. |
| `pose_graph_odometry_motion_filter.max_distance_meters` | double | not set (optional) | As above, by distance. |
| `pose_graph_odometry_motion_filter.max_angle_radians` | double | not set (optional) | As above, by angle. |

`TRAJECTORY_BUILDER.trajectory_builder_2d` and `trajectory_builder_3d` are the [2D](config-2d.md) and [3D](config-3d.md) tables. Both must be present, whichever one you use.

{: .warning }
> Old guides set `TRAJECTORY_BUILDER.pure_localization = true`. That key is no longer read, and setting it aborts the node. Use `pure_localization_trimmer`.

## Pose graph

Prefix: `POSE_GRAPH.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `optimize_every_n_nodes` | int | `90` | Run global optimization after this many new nodes. `0` turns global SLAM off while mapping, which is useful when tuning local SLAM. |
| `matcher_translation_weight` | double | `5e2` | Trust in the position of each node within its own submaps. |
| `matcher_rotation_weight` | double | `1.6e3` | Trust in its rotation. |
| `max_num_final_iterations` | int | `200` | Solver iterations for the final optimization. Must be greater than 0. |
| `global_sampling_ratio` | double | `0.003` | Fraction of node–submap pairs tried in the whole-submap search between unconnected trajectories. |
| `global_constraint_search_after_n_seconds` | double | `10.` | Search whole submaps if two trajectories have not been connected for this long. |
| `log_residual_histograms` | bool | `true` | Log residuals after optimization. Only has an effect in 3D. |

### Overlapping submaps trimmer

Prefix: `POSE_GRAPH.overlapping_submaps_trimmer_2d.`

Optional, and only for 2D. It deletes old submaps once newer ones cover the same area, which bounds the map's size during long operation. The table is commented out in `pose_graph.lua`, and these are its suggested values:

| Option | Type | Suggested | Effect |
|:--|:--|:--|:--|
| `fresh_submaps_count` | int | `1` | Number of newest submaps that count as covering a cell. |
| `min_covered_area` | double | `2` | Delete a submap if less than this area (m²) of it is still among the newest. |
| `min_added_submaps_count` | int | `5` | Only check after more than this many new submaps. |

## Constraint builder

Prefix: `POSE_GRAPH.constraint_builder.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `sampling_ratio` | double | `0.3` | Fraction of nearby node–submap pairs that are tried. The main lever for CPU load. |
| `max_constraint_distance` | double | `15.` | Only try nodes closer than this to the submap's origin. |
| `min_score` | double | `0.55` | Accept a loop closure only above this score (0–1). |
| `global_localization_min_score` | double | `0.6` | The same for whole-submap searches. |
| `loop_closure_translation_weight` | double | `1.1e4` | Trust in the position of a loop closure. |
| `loop_closure_rotation_weight` | double | `1e5` | Trust in its rotation. |
| `log_matches` | bool | `true` | Log every match found, and score histograms. |

### Loop closure search in 2D

Prefix: `POSE_GRAPH.constraint_builder.fast_correlative_scan_matcher.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `linear_search_window` | double | `7.` | Search this far in each direction from the current estimate. Must exceed the drift accumulated before a loop closes. |
| `angular_search_window` | double | `math.rad(30.)` | Search this far either side of the current heading. |
| `branch_and_bound_depth` | int | `7` | Number of precomputed coarser grids. Affects speed only. |

Prefix: `POSE_GRAPH.constraint_builder.ceres_scan_matcher.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `occupied_space_weight` | double | `20.` | Trust in the scan while refining a match. |
| `translation_weight` | double | `10.` | Resistance to moving from the match found. |
| `rotation_weight` | double | `1.` | Resistance to turning from it. |
| `ceres_solver_options.use_nonmonotonic_steps` | bool | `true` | Ceres solver setting. |
| `ceres_solver_options.max_num_iterations` | int | `10` | Iteration limit. |
| `ceres_solver_options.num_threads` | int | `1` | Threads for this solver. |

### Loop closure search in 3D

Prefix: `POSE_GRAPH.constraint_builder.fast_correlative_scan_matcher_3d.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `branch_and_bound_depth` | int | `8` | Number of precomputed grids. |
| `full_resolution_depth` | int | `3` | How many of those keep full resolution. |
| `min_rotational_score` | double | `0.77` | Discard headings whose histogram matches worse than this. |
| `min_low_resolution_score` | double | `0.55` | Discard matches that fit the coarse grid worse than this. |
| `linear_xy_search_window` | double | `5.` | Horizontal search distance. |
| `linear_z_search_window` | double | `1.` | Vertical search distance. |
| `angular_search_window` | double | `math.rad(15.)` | Search this far either side of the current heading. |

Prefix: `POSE_GRAPH.constraint_builder.ceres_scan_matcher_3d.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `occupied_space_weight_0` | double | `5.` | Trust in nearby points, matched against the fine grid. |
| `occupied_space_weight_1` | double | `30.` | Trust in full-range points, matched against the coarse grid. |
| `translation_weight` | double | `10.` | Resistance to moving from the match found. |
| `rotation_weight` | double | `1.` | Resistance to turning from it. |
| `only_optimize_yaw` | bool | `false` | Keep roll and pitch fixed. |
| `ceres_solver_options.use_nonmonotonic_steps` | bool | `false` | Ceres solver setting. |
| `ceres_solver_options.max_num_iterations` | int | `10` | Iteration limit. |
| `ceres_solver_options.num_threads` | int | `1` | Threads for this solver. |

## Optimization problem

Prefix: `POSE_GRAPH.optimization_problem.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `huber_scale` | double | `1e1` | Limits the influence of loop closures and landmarks that don't fit. Smaller values ignore outliers more strongly. |
| `acceleration_weight` | double | `1.1e2` | Trust in IMU acceleration. 3D only. |
| `rotation_weight` | double | `1.6e4` | Trust in IMU rotation. 3D only. |
| `local_slam_pose_translation_weight` | double | `1e5` | Trust in local SLAM's movement between nodes. |
| `local_slam_pose_rotation_weight` | double | `1e5` | Trust in its rotation. |
| `odometry_translation_weight` | double | `1e5` | Trust in odometry's movement between nodes. |
| `odometry_rotation_weight` | double | `1e5` | Trust in its rotation. Lower it, even to 0, for wheel odometry that turns inaccurately. |
| `fixed_frame_pose_translation_weight` | double | `1e1` | Trust in GPS positions. |
| `fixed_frame_pose_rotation_weight` | double | `1e2` | Trust in fixed-frame rotation. **Set it to `0.` with GPS**, see [GPS](your-robot.md#gps). |
| `fixed_frame_pose_use_tolerant_loss` | bool | `false` | Use a loss that tolerates small GPS errors. |
| `fixed_frame_pose_tolerant_loss_param_a` | double | `1` | First parameter of Ceres' `TolerantLoss`. |
| `fixed_frame_pose_tolerant_loss_param_b` | double | `1` | Second parameter. |
| `log_solver_summary` | bool | `false` | Log a full Ceres report after each optimization. |
| `use_online_imu_extrinsics_in_3d` | bool | `true` | Let the solver correct the IMU's mounting rotation. 3D only. |
| `fix_z_in_3d` | bool | `false` | Keep all heights fixed. It also **turns off all IMU terms** in the optimization. 3D only. |
| `ceres_solver_options.use_nonmonotonic_steps` | bool | `false` | Ceres solver setting. |
| `ceres_solver_options.max_num_iterations` | int | `50` | Iteration limit while mapping. |
| `ceres_solver_options.num_threads` | int | `7` | Threads for this solver, in addition to `num_background_threads`. |

*Source, in the core library: `configuration_files/`, `mapping/map_builder_interface.cc`, `mapping/trajectory_builder_interface.cc`, `mapping/pose_graph.cc`, `mapping/internal/constraints/constraint_builder.cc`, `mapping/internal/optimization/optimization_problem_options.cc`, `mapping/pose_graph_trimmer.cc`, `mapping/internal/2d/overlapping_submaps_trimmer_2d.cc`.*
