# configuration_files/mir-100-mapping.lua

`mir-100-mapping.lua` is the SLAM configuration for the Mir-100 autonomous
mobile robot, used by the offline mapping example.

## Purpose

The Mir-100 is a differential-drive robot with two laser scanners and an IMU.
This configuration maps it in 2D using Cartographer's 2D trajectory builder,
with the two scans merged into the SLAM pipeline.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames (`map`, `base_link`, `base_link`, `odom`).
- **`trajectory_builder_2d`**: 2D options tuned for the Mir-100.
- **`pose_graph`**: pose-graph optimizer options.

## Sensor Topics

The node options expect:

- `num_laser_scans = 2` — the Mir-100 has front (`scan_1`) and rear
  (`scan_2`) scanners.
- `imu_topic` — `/imu`
- `odom_topic` — `/odom`

## Usage

The `offline_mir_100_rviz.launch.py` launch file uses this configuration
with the Mir-100 bag. The launch remaps the configured topics to the bag's
actual topic names:

- `f_scan` → `scan_1`
- `b_scan` → `scan_2`
- `imu_data` → `imu`
- `odom` → `ignore_odom`
- `odom_enc` → `odom`

The robot model is `urdf/mir-100.urdf`.
