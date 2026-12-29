---
title: Configuration
nav_order: 6
has_children: true
has_toc: false
---

# Configuration
{: .no_toc }

Cartographer is configured in Lua. A configuration file returns one table, `options`, which holds the ROS options documented on this page and two large tables from the core library:

| Page | Options |
|:--|:--|
| This page | ROS integration: frames, sensors, publishing |
| [2D trajectory builder](config-2d.md) | `TRAJECTORY_BUILDER_2D`: local SLAM in 2D |
| [3D trajectory builder](config-3d.md) | `TRAJECTORY_BUILDER_3D`: local SLAM in 3D |
| [Map builder and pose graph](config-global.md) | `MAP_BUILDER`, `TRAJECTORY_BUILDER`, `POSE_GRAPH`: global SLAM, threads and localization |

1. TOC
{:toc}

## How configuration files work

```lua
include "map_builder.lua"           -- defines MAP_BUILDER and POSE_GRAPH
include "trajectory_builder.lua"    -- defines TRAJECTORY_BUILDER, _2D and _3D

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,
  -- ROS options go here
}

MAP_BUILDER.use_trajectory_builder_2d = true   -- change any default after the includes

return options
```

- `include` looks first in the directory given by `-configuration_directory`, then in the core library's installed `configuration_files` directory. You can include the shipped defaults without copying them.
- A file in your own directory hides the installed file of the same name.
- The same file cannot be included twice.
- Lua expressions work, for example `math.rad(20.)`. Besides the Lua standard library there are `include`, `choose(condition, a, b)` and `read(filename)`.
- All distances are in meters, times in seconds and angles in radians.

{: .warning }
> Every key is checked, and any mistake **aborts the node** instead of printing a warning:
>
> - A missing required key gives `Key '…' not in dictionary`.
> - An unknown or misspelled key **inside** `options` or a core table gives `Key '…' was used the wrong number of times.`
> - A misspelled *top-level* name, such as `TRAJECTORY_BULDER_2D.max_range = 8`, gives a Lua error (`attempt to index a nil value`).

*Source: core library `common/configuration_file_resolver.cc` and `common/lua_parameter_dictionary.cc`.*

### Checking a configuration

This prints the final configuration, with all includes resolved, without starting ROS:

```bash
cartographer_print_configuration \
  -configuration_directories ~/my_robot/config \
  -configuration_basename my_robot_2d.lua
```

Add `-subdictionary trajectory_builder.trajectory_builder_2d` to print only one part. The tool resolves includes and catches Lua errors, but it does not check for missing or unknown keys. Only the node does that.

## ROS options

These keys go directly in the `options` table. "Required" means the node aborts if the key is absent. There are no built-in defaults for required keys, so the last column shows the value used in the shipped `backpack_2d.lua`.

### Main tables

| Key | Type | Required | Effect |
|:--|:--|:--|:--|
| `map_builder` | table | yes | Always `MAP_BUILDER`. |
| `trajectory_builder` | table | yes | Always `TRAJECTORY_BUILDER`. |

### Frames

| Key | Type | Required | `backpack_2d.lua` | Effect |
|:--|:--|:--|:--|:--|
| `map_frame` | string | yes | `"map"` | Parent frame of all published poses, submaps and markers. |
| `tracking_frame` | string | yes | `"base_link"` | The frame SLAM tracks. All sensor data is transformed into it. With an IMU, this must be a frame at the IMU's position. |
| `published_frame` | string | yes | `"base_link"` | Child frame of the published transform. Use the root of your robot's TF tree: `"odom"` if something else publishes `odom → base_link`, otherwise the base frame. |
| `odom_frame` | string | yes | `"odom"` | Name of the frame Cartographer publishes between `map_frame` and `published_frame`. Used only if `provide_odom_frame` is true, but always required. |
| `provide_odom_frame` | bool | yes | `true` | Publish `map_frame → odom_frame → published_frame` instead of `map_frame → published_frame`. |
| `publish_frame_projected_to_2d` | bool | yes | `false` | Remove roll, pitch and height from published poses. |

See [TF frames](your-robot.md#tf-frames) for how to choose them.

### Sensors

| Key | Type | Required | `backpack_2d.lua` | Effect |
|:--|:--|:--|:--|:--|
| `num_laser_scans` | int ≥ 0 | yes | `0` | Number of `LaserScan` topics. |
| `num_multi_echo_laser_scans` | int ≥ 0 | yes | `1` | Number of `MultiEchoLaserScan` topics. |
| `num_point_clouds` | int ≥ 0 | yes | `0` | Number of `PointCloud2` topics. |
| `num_subdivisions_per_laser_scan` | int ≥ 1 | yes | `10` | Split each laser message into this many pieces, to correct for motion during the sweep. Applies to both laser types, not to point clouds. If you raise it, raise `num_accumulated_range_data` by the same factor. |
| `use_odometry` | bool | yes | `false` | Subscribe to `odom`. |
| `use_nav_sat` | bool | yes | `false` | Subscribe to `fix`. |
| `use_landmarks` | bool | yes | `false` | Subscribe to `landmark`. |

At least one range sensor is needed, so the three `num_…` counts must not all be zero. With one topic of a type, its name is `scan`, `echoes` or `points2`. With several, a number is added: `scan_1`, `scan_2` and so on.

There is no `use_imu` here. The IMU is always used in 3D, and in 2D it is controlled by [`TRAJECTORY_BUILDER_2D.use_imu_data`](config-2d.md#general).

### Timing and publishing

| Key | Type | Required | `backpack_2d.lua` | Effect |
|:--|:--|:--|:--|:--|
| `lookup_transform_timeout_sec` | double | yes | `0.2` | How long to wait for the TF of a sensor message. The offline node always uses 0. |
| `submap_publish_period_sec` | double | yes | `0.3` | Period of `submap_list`. |
| `pose_publish_period_sec` | double | yes | `5e-3` | Period of the published TF and `tracked_pose`. With `0` or less, neither they nor `scan_matched_points2` are published. |
| `trajectory_publish_period_sec` | double | yes | `30e-3` | Period of `trajectory_node_list` and `landmark_poses_list`. |
| `publish_to_tf` | bool | no (`true`) | not set | Broadcast transforms on `/tf`. |
| `publish_tracked_pose` | bool | no (`false`) | not set | Publish the pose of `tracking_frame` on `tracked_pose`. |
| `use_pose_extrapolator` | bool | no (`true`) | `true` | If true, published poses are extrapolated to the current time. If false, the last scan-matched pose is published with its own time stamp, so TF updates only once per scan. |

Periods are converted to whole milliseconds. Setting a period below `1e-3` gives a timer period of 0, which runs as fast as possible.

### Sampling

| Key | Type | Required | `backpack_2d.lua` | Effect |
|:--|:--|:--|:--|:--|
| `rangefinder_sampling_ratio` | double 0–1 | yes | `1.` | Fraction of range messages used. |
| `odometry_sampling_ratio` | double 0–1 | yes | `1.` | Fraction of odometry messages used. |
| `fixed_frame_pose_sampling_ratio` | double 0–1 | yes | `1.` | Fraction of `NavSatFix` messages used. |
| `imu_sampling_ratio` | double 0–1 | yes | `1.` | Fraction of IMU messages used. |
| `landmarks_sampling_ratio` | double 0–1 | yes | `1.` | Fraction of landmark messages used. |

A ratio of 0 discards every message. Because the node still waits for that sensor, SLAM then never starts. To ignore a sensor, turn it off with its `use_…` option instead.

*Source: `src/node_options.cpp`, `src/trajectory_options.cpp`, `include/cartographer_ros/node_options.h`, `src/node.cpp`.*

## Shipped configuration files

`cartographer_ros` installs these in `share/cartographer_ros/configuration_files`:

| File | Use |
|:--|:--|
| `backpack_2d.lua`, `backpack_3d.lua` | Mapping with the demo backpacks |
| `backpack_2d_localization.lua`, `backpack_3d_localization.lua` | [Pure localization](localization.md) in a saved map |
| `backpack_2d_localization_evaluation.lua` | The 2D localization file, tuned for speed and without the `odom` frame |
| `revo_lds.lua` | 2D with one low-cost laser and no IMU. A good starting point for small robots. |
| `taurob_tracker.lua` | 3D with one spinning laser, an IMU and odometry |
| `mir-100-mapping.lua` | 2D with two lasers, an IMU, odometry and landmarks |
| `pr2.lua` | 2D for the PR2. Its launch file was not ported. |
| `visualize_pbstream.lua` | Used by `visualize_pbstream.launch.py` |
| `assets_writer_backpack_2d.lua`, `assets_writer_backpack_2d_ci.lua`, `assets_writer_backpack_3d.lua`, `assets_writer_ros_map.lua` | [Assets writer](assets-writer.md) pipelines |
| `transform.lua` | Included by the assets writer files. Defines `XY_TRANSFORM`, `XZ_TRANSFORM` and `YZ_TRANSFORM`. |
| `backpack_2d_server.lua` | For the gRPC server, which is [not built](not-ported.md) |
| `demo_2d.rviz`, `demo_3d.rviz` | [RViz](rviz.md) configurations |
