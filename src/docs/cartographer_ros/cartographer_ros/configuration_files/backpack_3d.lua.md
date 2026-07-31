# configuration_files/backpack_3d.lua

`backpack_3d.lua` is the standard 3D SLAM configuration for the Cartographer
backpack robot.

## Purpose

This configuration enables Cartographer's 3D trajectory builder
(`use_trajectory_builder_3d = true`), which builds a 3D map from the backpack
3D lidar. It is the 3D counterpart of `backpack_2d.lua`.

## Structure

The file includes the shared `transform.lua` options and defines:

- **`map_builder`**: 3D trajectory builder enabled, 2D disabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames.
- **`trajectory_builder_3d`**: the 3D trajectory builder options, including
  the IMU handling and the submap resolution for 3D.
- **`pose_graph`**: the pose-graph optimizer options.

## Sensor Topics

The node options expect:

- `imu_topic` — `/imu_data`
- `odom_topic` — `/odom`
- `point_cloud_topics` — `/points2` (the 3D lidar point cloud)

## Usage

This configuration is loaded by:

- `launch/backpack_3d.launch.py` — online 3D mapping demo.
- `launch/demo_backpack_3d.launch.py` — demo with RViz (`demo_3d.rviz`).

The 3D map is visualized in RViz using the `PointCloud2` submap and
trajectory displays configured in `demo_3d.rviz`.
