---
title: 3D trajectory builder
parent: Configuration
nav_order: 2
---

# 3D trajectory builder options
{: .no_toc }

Options for local SLAM in 3D. Defaults come from the core library's `configuration_files/trajectory_builder_3d.lua`. Every key is required, but including that file sets them all.

There is no `use_imu_data` here, because 3D always needs an IMU.

1. TOC
{:toc}

## General

Prefix: `TRAJECTORY_BUILDER_3D.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `min_range` | double | `1.` | Drop returns closer than this. |
| `max_range` | double | `60.` | Drop returns beyond this. Set in the file as `MAX_3D_RANGE`. |
| `num_accumulated_range_data` | int | `1` | Number of `PointCloud2` messages that make up one scan. **Choose this first**: use `1` if your driver publishes full revolutions, and more if it publishes single packets. |
| `voxel_filter_size` | double | `0.15` | Edge length of the voxel filter. Half this size is also applied to each message as it arrives. |
| `use_online_correlative_scan_matching` | bool | `false` | Search around the predicted pose before Ceres refines it. Very expensive in 3D. |
| `rotational_histogram_size` | int | `120` | Buckets of the histogram that compares headings during loop closure. |
| `imu_gravity_time_constant` | double | `10.` | Averaging time for gravity, used **only** by the ROS node to extrapolate published poses. For SLAM itself, change `pose_extrapolator.constant_velocity.imu_gravity_time_constant`. |
| `use_intensities` | bool | `false` | Match on lidar intensity as well as position. **Leave it off in ROS**, see below. |

{: .bug }
> `use_intensities = true` cannot work with `cartographer_ros`. `SensorBridge::HandleRangefinder` always passes an empty list of intensities, and the core library aborts with `Passed point cloud has inconsistent number of intensities and ranges.`

## Adaptive voxel filters

Two thinned copies of the scan are matched together: a dense one of nearby points against the fine grid, and a sparse one of the full range against the coarse grid.

Prefix: `TRAJECTORY_BUILDER_3D.high_resolution_adaptive_voxel_filter.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `max_length` | double | `2.` | Largest voxel edge the filter may choose. |
| `min_num_points` | int | `150` | Shrink the voxels until at least this many points remain. |
| `max_range` | double | `15.` | Only use points closer than this. |

Prefix: `TRAJECTORY_BUILDER_3D.low_resolution_adaptive_voxel_filter.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `max_length` | double | `4.` | As above, for the sparse copy. |
| `min_num_points` | int | `200` | As above. |
| `max_range` | double | `60.` | As above. |

## Real-time correlative scan matcher

Prefix: `TRAJECTORY_BUILDER_3D.real_time_correlative_scan_matcher.`

Used only if `use_online_correlative_scan_matching` is true.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `linear_search_window` | double | `0.15` | Search this far in each direction, in x, y and z. |
| `angular_search_window` | double | `math.rad(1.)` | Search this far about each axis. |
| `translation_delta_cost_weight` | double | `1e-1` | Penalty for moving away from the prediction. |
| `rotation_delta_cost_weight` | double | `1e-1` | Penalty for turning away from the prediction. |

## Ceres scan matcher

Prefix: `TRAJECTORY_BUILDER_3D.ceres_scan_matcher.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `occupied_space_weight_0` | double | `1.` | Trust in the nearby points, matched against the fine grid. |
| `occupied_space_weight_1` | double | `6.` | Trust in the full-range points, matched against the coarse grid. |
| `intensity_cost_function_options_0.weight` | double | `0.5` | Only with `use_intensities`. |
| `intensity_cost_function_options_0.huber_scale` | double | `0.3` | Only with `use_intensities`. |
| `intensity_cost_function_options_0.intensity_threshold` | double | `40` | Only with `use_intensities`. |
| `translation_weight` | double | `5.` | Trust in the predicted position. |
| `rotation_weight` | double | `4e2` | Trust in the starting orientation. High, because the IMU is good at this. |
| `only_optimize_yaw` | bool | `false` | Keep roll and pitch as predicted. |
| `ceres_solver_options.use_nonmonotonic_steps` | bool | `false` | [Ceres solver](http://ceres-solver.org/) setting. |
| `ceres_solver_options.max_num_iterations` | int | `12` | Iteration limit per scan. |
| `ceres_solver_options.num_threads` | int | `1` | Threads for this solver. |

## Motion filter

Prefix: `TRAJECTORY_BUILDER_3D.motion_filter.`

A scan is inserted if it exceeds **any** of these limits since the last inserted scan.

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `max_time_seconds` | double | `0.5` | Time since the last insertion. |
| `max_distance_meters` | double | `0.1` | Distance moved. |
| `max_angle_radians` | double | `0.004` | Angle turned. |

## Submaps

Prefix: `TRAJECTORY_BUILDER_3D.submaps.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `high_resolution` | double | `0.10` | Cell size of the fine grid. |
| `high_resolution_max_range` | double | `20.` | Only points closer than this enter the fine grid. |
| `low_resolution` | double | `0.45` | Cell size of the coarse grid. |
| `num_range_data` | int | `160` | Scans before a new submap is started. Each submap receives twice this number. |
| `range_data_inserter.hit_probability` | double | `0.55` | Occupancy update for a hit. Must be greater than 0.5. |
| `range_data_inserter.miss_probability` | double | `0.49` | Occupancy update for a pass-through. Must be less than 0.5. |
| `range_data_inserter.num_free_space_voxels` | int | `2` | Mark at most this many voxels in front of each hit as free. 0 disables free space. |
| `range_data_inserter.intensity_threshold` | double | `40` | Ignore intensities above this. Only matters with `use_intensities`. |

## Pose extrapolator

Prefix: `TRAJECTORY_BUILDER_3D.pose_extrapolator.`

| Option | Type | Default | Effect |
|:--|:--|:--|:--|
| `use_imu_based` | bool | `false` | Use the optimization-based extrapolator configured under `imu_based` instead of the constant-velocity one. The shipped file marks its parameters as not yet tuned. |
| `constant_velocity.imu_gravity_time_constant` | double | `10.` | Averaging time for the gravity direction. |
| `constant_velocity.pose_queue_duration` | double | `0.001` | Time span over which velocity is estimated from past poses. |
| `imu_based.pose_queue_duration` | double | `5.` | Time span of poses and IMU data to optimize over. |
| `imu_based.gravity_constant` | double | `9.806` | Gravity in m/s². |
| `imu_based.pose_translation_weight` | double | `1.` | Trust in past positions. |
| `imu_based.pose_rotation_weight` | double | `1.` | Trust in past orientations. |
| `imu_based.imu_acceleration_weight` | double | `1.` | Trust in the accelerometer. |
| `imu_based.imu_rotation_weight` | double | `1.` | Trust in the gyroscope. |
| `imu_based.odometry_translation_weight` | double | `1.` | Trust in odometry translation. |
| `imu_based.odometry_rotation_weight` | double | `1.` | Trust in odometry rotation. |
| `imu_based.solver_options.use_nonmonotonic_steps` | bool | `false` | Ceres solver setting. |
| `imu_based.solver_options.max_num_iterations` | int | `10` | Iteration limit. |
| `imu_based.solver_options.num_threads` | int | `1` | Threads for this solver. |

*Source, in the core library: `configuration_files/trajectory_builder_3d.lua`, `mapping/internal/3d/local_trajectory_builder_options_3d.cc`, `mapping/internal/3d/local_trajectory_builder_3d.cc`, `mapping/3d/submap_3d.cc`, and the option parsers for each component named above. In `cartographer_ros`: `src/sensor_bridge.cpp`.*
