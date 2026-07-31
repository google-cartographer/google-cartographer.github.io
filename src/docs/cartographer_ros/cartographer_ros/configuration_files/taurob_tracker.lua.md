# configuration_files/taurob_tracker.lua

`taurob_tracker.lua` is the SLAM configuration for the Taurob Tracker robot,
used by the Taurob demo.

## Purpose

The Taurob Tracker is a tracked (crawler) inspection robot with a 2D laser
and an IMU. This configuration runs 2D SLAM for the tracker.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames.
- **`trajectory_builder_2d`**: 2D options tuned for the tracked robot.
- **`pose_graph`**: pose-graph optimizer options.

## Sensor Topics

The node options expect:

- `num_laser_scans = 1`
- `imu_topic` — the tracker's IMU topic.
- `odom_topic` — the tracker's odometry topic.

## Usage

The `taurob_tracker.launch.py` and `demo_taurob_tracker.launch.py` launch
files start the `cartographer_node` with this configuration. The robot model
is provided by the tracker's URDF, which the launch files reference.
