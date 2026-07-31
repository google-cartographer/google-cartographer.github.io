# configuration_files/revo_lds.lua

`revo_lds.lua` is the SLAM configuration for a robot using the Revo LDS
(2D laser distance sensor), used by the Revo demo.

## Purpose

The Revo LDS is a low-cost spinning 2D laser scanner. This configuration runs
2D SLAM with a single laser scan and optional odometry/IMU, as shown in the
Cartographer Revo demo.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames.
- **`trajectory_builder_2d`**: 2D options tuned for the Revo LDS (e.g.
  `use_imu_data` can be set depending on whether the robot provides an IMU).
- **`pose_graph`**: pose-graph optimizer options.

## Sensor Topics

The node options expect:

- `num_laser_scans = 1`
- `scan_topic` — the laser scan topic (e.g. `/scan`).
- `odom_topic` — `/odom` (optional depending on the robot).

## Usage

The `demo_revo_lds.launch.py` launch file starts the `cartographer_node`
with this configuration and plays the Revo bag, remapping topics as needed.
