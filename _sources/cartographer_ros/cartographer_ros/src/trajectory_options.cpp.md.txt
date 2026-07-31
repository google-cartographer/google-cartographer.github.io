# src/trajectory_options.cpp

`trajectory_options.cpp` implements the construction and loading logic for
`TrajectoryOptions` (declared in
`include/cartographer_ros/trajectory_options.h`).

## Loading from Lua

The central function `CreateTrajectoryOptions` builds a `TrajectoryOptions`
from a Cartographer Lua configuration dictionary:

- **`TrajectoryBuilderOptions`**: reads the `trajectory_builder_2d` (or
  `trajectory_builder_3d`) section and calls the corresponding
  `CreateTrajectoryBuilderOptions` function to fill the protobuf options.
  This sets the laser-scan options (range, miss probability, etc.), the
  submap options, and the pose-graph options.
- **Topic names**: the `Topics` sub-struct is filled with the scan, point
  cloud, imu, odometry, and landmark topics from the config.
- **URDF and frames**: `urdf_filename`, `tracking_frame`, and
  `published_frame` are read (with defaults from `node_constants.h`).
- **`use_odometry`**: read directly from the config.

## Relationship to the Sensor Ids

The topics in `TrajectoryOptions::Topics` are what the `Node` uses to build
the `std::set<SensorId>` passed to `MapBuilderBridge::AddTrajectory`. The
Lua configuration's `*_topic` settings therefore determine which ROS topics
the node subscribes to for each trajectory.

## Validation

`CreateTrajectoryOptions` validates the config (e.g. checking that a 3D
configuration uses a 3D trajectory builder) and logs errors when the
requested configuration is invalid.
