# configuration_files/pr2.lua

`pr2.lua` is the SLAM configuration for the PR2 robot, used by the PR2 demo.

## Purpose

The PR2 uses a tilting 3D laser (the `laser_tilt_link` Hokuyo). This
configuration runs 2D SLAM with the PR2's laser and odometry, as shown in the
classic Cartographer PR2 demo.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames for the PR2 (`map`, `base_link`, `base_link`, `odom`).
- **`trajectory_builder_2d`**: 2D options, including IMU handling.
- **`pose_graph`**: pose-graph optimizer options.

## Sensor Topics

The node options expect:

- `num_laser_scans = 1`
- `imu_topic` — `/imu/data`
- `odom_topic` — `/odom`
- `scan_topic` — `/laser_tilt_scan` (remapped from the demo bag's
  `horizontal_laser_2d`)

## Usage

The `demo_pr2.launch` launch file (a legacy ROS 1 launch) starts the
`cartographer_node` with this configuration, remaps `echoes` to
`horizontal_laser_2d`, and plays the PR2 bag. The robot model is described by
the PR2 URDF from the bag's TF messages.
