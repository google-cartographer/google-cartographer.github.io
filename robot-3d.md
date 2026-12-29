---
title: 3D example
parent: Your own robot
nav_order: 2
---

# 3D example
{: .no_toc }

A robot with a spinning multi-beam lidar and an IMU, but no odometry. It publishes full revolutions on `/points`, and the IMU on `/imu/data`.

1. TOC
{:toc}

## Before you start

3D depends on good data much more than 2D does. Check three things first:

1. **The IMU works and is mounted correctly in TF.** Its frame must be `tracking_frame`, or be at the same position.
2. **Each point has a `time` field.** See [Point clouds](your-robot.md#point-clouds). Without it, walls blur whenever the robot moves.
3. **The angle between lidar and IMU is right** in the URDF.

## Configuration

Set up a package as in the [2D example](robot-2d.md#create-a-package), then save this as `config/my_robot_3d.lua`:

```lua
include "map_builder.lua"
include "trajectory_builder.lua"

options = {
  map_builder = MAP_BUILDER,
  trajectory_builder = TRAJECTORY_BUILDER,

  -- Frames
  map_frame = "map",
  tracking_frame = "imu_link",       -- must be the IMU's frame in 3D
  published_frame = "base_link",     -- nothing else publishes odometry, so the base frame
  odom_frame = "odom",
  provide_odom_frame = true,         -- Cartographer publishes map -> odom -> base_link
  publish_frame_projected_to_2d = false,

  -- Sensors (the IMU is always used in 3D; topic: imu)
  num_laser_scans = 0,
  num_multi_echo_laser_scans = 0,
  num_point_clouds = 1,              -- topic: points2
  num_subdivisions_per_laser_scan = 1,
  use_odometry = false,
  use_nav_sat = false,
  use_landmarks = false,

  -- Timing
  lookup_transform_timeout_sec = 0.2,
  submap_publish_period_sec = 0.3,
  pose_publish_period_sec = 5e-3,
  trajectory_publish_period_sec = 30e-3,

  -- Use every message
  rangefinder_sampling_ratio = 1.,
  odometry_sampling_ratio = 1.,
  fixed_frame_pose_sampling_ratio = 1.,
  imu_sampling_ratio = 1.,
  landmarks_sampling_ratio = 1.,
}

MAP_BUILDER.use_trajectory_builder_3d = true
MAP_BUILDER.num_background_threads = 7             -- up to your number of CPU cores

-- 1 if each message is a full revolution. If your driver sends single packets,
-- use the number of packets per revolution.
TRAJECTORY_BUILDER_3D.num_accumulated_range_data = 1
TRAJECTORY_BUILDER_3D.min_range = 0.5
TRAJECTORY_BUILDER_3D.max_range = 60.

-- Global SLAM settings taken from the shipped backpack_3d.lua
POSE_GRAPH.optimization_problem.huber_scale = 5e2
POSE_GRAPH.optimize_every_n_nodes = 320
POSE_GRAPH.constraint_builder.sampling_ratio = 0.03
POSE_GRAPH.optimization_problem.ceres_solver_options.max_num_iterations = 10
POSE_GRAPH.constraint_builder.min_score = 0.62
POSE_GRAPH.constraint_builder.global_localization_min_score = 0.66

return options
```

### num_accumulated_range_data

This is the setting people most often get wrong. It is the number of *messages* that make up one scan, and one scan should be about one revolution.

| Your driver publishes | Set it to |
|:--|:--|
| One message per revolution | `1` |
| One message per packet | Packets per revolution |
| Two lidars, one message per revolution each | `2` |

The shipped `backpack_3d.lua` uses `160`, because its two lidars publish single packets. Copying that value to a robot that publishes full revolutions makes it combine 160 revolutions into one scan.

## Launch file

Use the [2D launch file](robot-2d.md#launch-file) with these remappings for `cartographer_node`:

```python
remappings=[
    ('points2', 'points'),
    ('imu', 'imu/data'),
],
```

Then start it with the 3D configuration:

```bash
ros2 launch my_robot_slam slam.launch.py configuration_basename:=my_robot_3d.lua
```

## What to expect

- The robot must stand still for a moment at the start, while gravity is estimated.
- `/map` is a projection of all submaps, so floors and ceilings show up as gray areas. It is good for a quick look, but not for navigation. For a usable 2D map or a point cloud, use the [assets writer](assets-writer.md), and remove the floor with `vertical_range_filter`.
- 3D needs far more CPU than 2D. If it can't keep up, see [Too slow](tuning.md#too-slow).

*The configuration was tested on Jazzy with simulated lidar and IMU data, using the offline node. In that test, a cloud whose time field was called `t` instead of `time` gave visibly blurred walls.*
