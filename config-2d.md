---
title: 2D trajectory builder
parent: Configuration
nav_order: 1
---

# 2D trajectory builder options
{: .no_toc }

Options for local SLAM in 2D. Defaults come from the core library's `configuration_files/trajectory_builder_2d.lua`. Every key is required, but including that file sets them all, so you only write the ones you change. [How it works](how-it-works.md#local-slam) explains what each stage does, and [Tuning](tuning.md) explains which ones to change first.

1. TOC
{:toc}

## General

Prefix: `TRAJECTORY_BUILDER_2D.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `use_imu_data` | bool | `true` | Subscribe to `imu` and wait for it. **Set to `false` if you have no IMU**, or nothing will happen. |
| `min_range` | double | `0.` | Drop returns closer than this. Set it to just beyond any part of the robot the sensor can see. |
| `max_range` | double | `30.` | Returns beyond this count as free space, not obstacles. |
| `missing_data_ray_length` | double | `5.` | Length of the free-space ray inserted for a return beyond `max_range`. |
| `min_z` | double | `-0.8` | Drop points below this height, relative to the tracking frame after leveling. |
| `max_z` | double | `2.` | Drop points above this height. Matters when you use a `PointCloud2` in 2D. |
| `num_accumulated_range_data` | int | `1` | Number of range messages (or subdivisions) that make up one scan. |
| `voxel_filter_size` | double | `0.025` | Edge length of the voxel filter applied to each scan. |
| `use_online_correlative_scan_matching` | bool | `false` | Search around the predicted pose before Ceres refines it. Costly, but robust without good odometry or an IMU. |
| `imu_gravity_time_constant` | double | `10.` | Averaging time for gravity, used **only** by the ROS node to extrapolate published poses. For SLAM itself, change `pose_extrapolator.constant_velocity.imu_gravity_time_constant`. |

## Adaptive voxel filter

Prefix: `TRAJECTORY_BUILDER_2D.adaptive_voxel_filter.`

Thins the scan used for matching, both in local SLAM and in the loop closure search.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `max_length` | double | `0.5` | Largest voxel edge the filter may choose. |
| `min_num_points` | int | `200` | Shrink the voxels until at least this many points remain. |
| `max_range` | double | `50.` | Drop points further away than this before filtering. |

{: .note }
> `TRAJECTORY_BUILDER_2D.loop_closure_adaptive_voxel_filter` has the same three keys (defaults `max_length` = `0.9`, `min_num_points` = `100`, `max_range` = `50.`). They must be present, but **nothing uses them**. The loop closure search uses the points from `adaptive_voxel_filter`.

## Real-time correlative scan matcher

Prefix: `TRAJECTORY_BUILDER_2D.real_time_correlative_scan_matcher.`

Used only if `use_online_correlative_scan_matching` is true.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `linear_search_window` | double | `0.1` | Search this far in each direction from the predicted position. |
| `angular_search_window` | double | `math.rad(20.)` | Search this far either side of the predicted heading. |
| `translation_delta_cost_weight` | double | `1e-1` | Penalty for moving away from the predicted position. |
| `rotation_delta_cost_weight` | double | `1e-1` | Penalty for turning away from the predicted heading. |

The windows must cover the largest error in the prediction between two scans. CPU cost grows with the square of the linear window, and linearly with the angular window.

## Ceres scan matcher

Prefix: `TRAJECTORY_BUILDER_2D.ceres_scan_matcher.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `occupied_space_weight` | double | `1.` | Trust in the scan. Must be greater than 0. |
| `translation_weight` | double | `10.` | Trust in the predicted position. Must be greater than 0. |
| `rotation_weight` | double | `40.` | Trust in the starting heading: the prediction, or the correlative matcher's result if that is on. Must be greater than 0. |
| `ceres_solver_options.use_nonmonotonic_steps` | bool | `false` | [Ceres solver](http://ceres-solver.org/) setting. |
| `ceres_solver_options.max_num_iterations` | int | `20` | Iteration limit per scan. |
| `ceres_solver_options.num_threads` | int | `1` | Threads for this solver. Must be greater than 0. |

Only the ratios between the three weights matter, not their absolute values.

## Motion filter

Prefix: `TRAJECTORY_BUILDER_2D.motion_filter.`

A scan is inserted, and becomes a pose graph node, if it exceeds **any** of these limits since the last inserted scan.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `max_time_seconds` | double | `5.` | Time since the last insertion. |
| `max_distance_meters` | double | `0.2` | Distance moved. |
| `max_angle_radians` | double | `math.rad(1.)` | Angle turned. |

## Submaps

Prefix: `TRAJECTORY_BUILDER_2D.submaps.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `num_range_data` | int | `90` | Scans before a new submap is started. Each submap receives twice this number. |
| `grid_options_2d.grid_type` | string | `"PROBABILITY_GRID"` | `"PROBABILITY_GRID"` or `"TSDF"`. Must match the inserter type below. |
| `grid_options_2d.resolution` | double | `0.05` | Cell size. Affects accuracy, memory and CPU time. |
| `range_data_inserter.range_data_inserter_type` | string | `"PROBABILITY_GRID_INSERTER_2D"` | `"PROBABILITY_GRID_INSERTER_2D"` or `"TSDF_INSERTER_2D"`. Any other combination with `grid_type` aborts the node. |

### Probability grid inserter

Prefix: `TRAJECTORY_BUILDER_2D.submaps.range_data_inserter.probability_grid_range_data_inserter.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `insert_free_space` | bool | `true` | Mark the cells between sensor and hit as free. This key alone may be left out. |
| `hit_probability` | double | `0.55` | Occupancy update for a hit. Must be greater than 0.5. Higher values fill in walls faster. |
| `miss_probability` | double | `0.49` | Occupancy update for a pass-through. Must be less than 0.5. Lower values clear moving objects faster. |

### TSDF inserter

Prefix: `TRAJECTORY_BUILDER_2D.submaps.range_data_inserter.tsdf_range_data_inserter.`

Used only with `grid_type = "TSDF"`, an alternative map type that stores the distance to the nearest surface. None of the shipped configurations use it.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `truncation_distance` | double | `0.3` | Distances are only stored this close to a surface. |
| `maximum_weight` | double | `10.` | Upper limit of a cell's accumulated weight. |
| `update_free_space` | bool | `false` | Also update cells all the way from the sensor to the hit. |
| `normal_estimation_options.num_normal_samples` | int | `4` | Neighboring points used to estimate a surface normal. |
| `normal_estimation_options.sample_radius` | double | `0.5` | Only use neighbors within this distance. |
| `project_sdf_distance_to_scan_normal` | bool | `true` | Measure distance along the surface normal rather than along the ray. |
| `update_weight_range_exponent` | int | `0` | Weight updates by 1/range to this power. |
| `update_weight_angle_scan_normal_to_ray_kernel_bandwidth` | double | `0.5` | Down-weights rays that hit a surface at a shallow angle. |
| `update_weight_distance_cell_to_hit_kernel_bandwidth` | double | `0.5` | Down-weights cells far from the hit. |

## Pose extrapolator

Prefix: `TRAJECTORY_BUILDER_2D.pose_extrapolator.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `use_imu_based` | bool | `false` | Must stay `false` in 2D. Setting it aborts the node. |
| `constant_velocity.imu_gravity_time_constant` | double | `10.` | Averaging time for the gravity direction. Shorter reacts faster but lets acceleration disturb the estimate. |
| `constant_velocity.pose_queue_duration` | double | `0.001` | Time span over which velocity is estimated from past poses. The default means "between the last two poses". |

The `imu_based` table is required but unused in 2D: `pose_queue_duration` (`5.`), `gravity_constant` (`9.806`), `pose_translation_weight` (`1.`), `pose_rotation_weight` (`1.`), `imu_acceleration_weight` (`1.`), `imu_rotation_weight` (`1.`), `odometry_translation_weight` (`1.`), `odometry_rotation_weight` (`1.`), and a `solver_options` table with `use_nonmonotonic_steps` (`false`), `max_num_iterations` (`10`) and `num_threads` (`1`).

*Source, in the core library: `configuration_files/trajectory_builder_2d.lua`, `mapping/internal/2d/local_trajectory_builder_options_2d.cc`, `mapping/internal/2d/local_trajectory_builder_2d.cc`, and the option parsers for each component named above.*
