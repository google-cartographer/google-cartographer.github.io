# cartographer_ros

`cartographer_ros` is a ROS 2 package that integrates the Cartographer SLAM
library with the Robot Operating System. It provides the ROS interfaces
(nodes, messages, topic bridges, configuration files, and launch files) that
let a robot run real-time 2D and 3D simultaneous localization and mapping
(SLAM) using Cartographer's pose-graph-based backend.

This package, together with the `cartographer_ros_msgs` and
`cartographer_rviz` packages, forms the ROS 2 version of the Cartographer ROS
integration. The code in this directory was ported to ROS 2 by Wyca Robotics
and is licensed under the Apache License 2.0.

## Purpose

Cartographer is a sensor-based SLAM library. On its own it is a C++ library
with no notion of ROS, topics, transforms, or `sensor_msgs`. `cartographer_ros`
bridges that gap:

- It subscribes to ROS topics carrying laser scans, IMU data, odometry, and
  landmark observations.
- It converts ROS 2 message types (e.g. `sensor_msgs/LaserScan`,
  `sensor_msgs/PointCloud2`, `sensor_msgs/Imu`, `nav_msgs/Odometry`) into
  Cartographer's internal `cartographer::sensor::*` data types.
- It feeds those measurements into Cartographer's `MapBuilder`, which
  maintains the pose graph and performs scan matching.
- It publishes the resulting trajectory, submaps, and maps back to ROS so they
  can be visualized and used by the rest of the robot's software stack.

## Components

The package is organized around a small number of executables and libraries:

- `cartographer_node` — the real-time online SLAM node (2D and 3D).
- `cartographer_occupancy_grid_node` — publishes an occupancy grid
  (2D cost map) built from the current Cartographer map.
- `cartographer_offline_node` — processes one or more ROS 2 bag files
  offline to build a complete pose graph.
- `cartographer_assets_writer` — post-processes a finished pose graph
  (`.pbstream` file) into assets such as point clouds, maps, and PLY/XYZ
  output using Lua-configured pipelines.
- `cartographer_pbstream_map_publisher` — publishes a saved pose graph from a
  `.pbstream` file as ROS topics so it can be visualized without a live robot.
- `cartographer_pbstream_to_ros_map` — converts a `.pbstream` file to a ROS
  occupancy-grid map (`.pgm`/`.yaml`) on disk.
- `cartographer_rosbag_validate` — checks that a ROS 2 bag file has all the
  data required by a Cartographer configuration.

The core C++ logic lives in a set of libraries defined in `CMakeLists.txt`:
`node` (the `Node` class), `map_builder_bridge`, `sensor_bridge`,
`tf_bridge`, `msg_conversion`, `time_conversion`, `offline_node`, and
`assets_writer`. These libraries are described in detail in the file-by-file
documentation under `include/cartographer_ros/` and `src/`.

## Repository Layout

The documentation tree in this directory mirrors the layout of the source
package:

- `CMakeLists.txt` and `package.xml` — build system and package metadata.
- `include/cartographer_ros/` — public C++ headers of the node libraries.
- `src/` — C++ implementation files, executables, and tests.
- `configuration_files/` — Lua configuration files and RViz configs.
- `launch/` — ROS 2 launch files and legacy ROS 1 launch files.
- `urdf/` — robot model definitions used to set up fixed frames.

See the [quickstart](quickstart.md) for build and usage instructions, and the
file-by-file pages for details on each source file.

## Cross-References

- [Cartographer Core Library](../../index.md) — Underlying SLAM library (cartographer/mapping, cartographer/sensor, cartographer/common)
- [cartographer_ros_msgs](../cartographer_ros_msgs/index.md) — ROS message and service definitions
- [cartographer_rviz](../cartographer_rviz/index.md) — RViz visualization plugin

## Contents

```{toctree}
:maxdepth: 2
:caption: cartographer_ros Documentation

quickstart
CMakeLists.txt
package.xml
../cartographer_ros_msgs/index
../cartographer_rviz/index
include/cartographer_ros/node.h
include/cartographer_ros/node_options.h
include/cartographer_ros/trajectory_options.h
include/cartographer_ros/node_constants.h
include/cartographer_ros/offline_node.h
include/cartographer_ros/map_builder_bridge.h
include/cartographer_ros/sensor_bridge.h
include/cartographer_ros/tf_bridge.h
include/cartographer_ros/msg_conversion.h
include/cartographer_ros/time_conversion.h
include/cartographer_ros/playable_bag.h
include/cartographer_ros/ros_log_sink.h
include/cartographer_ros/ros_map.h
include/cartographer_ros/ros_map_writing_points_processor.h
include/cartographer_ros/submap.h
include/cartographer_ros/urdf_reader.h
include/cartographer_ros/assets_writer.h
include/cartographer_ros/metrics/family_factory.h
include/cartographer_ros/metrics/internal/family.h
include/cartographer_ros/metrics/internal/counter.h
include/cartographer_ros/metrics/internal/gauge.h
include/cartographer_ros/metrics/internal/histogram.h
src/node.cpp
src/node_main.cpp
src/map_builder_bridge.cpp
src/sensor_bridge.cpp
src/tf_bridge.cpp
src/msg_conversion.cpp
src/time_conversion.cpp
src/node_options.cpp
src/trajectory_options.cpp
src/node_constants.cpp
src/offline_node.cpp
src/offline_node_main.cpp
src/playable_bag.cpp
src/ros_log_sink.cpp
src/ros_map.cpp
src/ros_map_writing_points_processor.cpp
src/submap.cpp
src/urdf_reader.cpp
src/occupancy_grid_node_main.cpp
src/pbstream_map_publisher_main.cpp
src/pbstream_to_ros_map_main.cpp
src/rosbag_validate_main.cpp
src/assets_writer.cpp
src/assets_writer_main.cpp
src/cartographer_grpc/node_grpc_main.cpp
src/cartographer_grpc/offline_node_grpc_main.cpp
src/dev/pbstream_trajectories_to_rosbag_main.cpp
src/dev/rosbag_publisher_main.cpp
src/dev/trajectory_comparison_main.cpp
src/metrics/family_factory.cpp
src/metrics/internal/family.cpp
src/metrics/internal/histogram.cpp
src/configuration_files_test.cpp
src/msg_conversion_test.cpp
src/time_conversion_test.cpp
src/metrics/internal/metrics_test.cpp
configuration_files/backpack_2d.lua
configuration_files/backpack_2d_localization.lua
configuration_files/backpack_2d_localization_evaluation.lua
configuration_files/backpack_2d_server.lua
configuration_files/backpack_3d.lua
configuration_files/backpack_3d_localization.lua
configuration_files/assets_writer_backpack_2d.lua
configuration_files/assets_writer_backpack_2d_ci.lua
configuration_files/assets_writer_backpack_3d.lua
configuration_files/assets_writer_ros_map.lua
configuration_files/demo_2d.rviz
configuration_files/demo_3d.rviz
configuration_files/mir-100-mapping.lua
configuration_files/pr2.lua
configuration_files/revo_lds.lua
configuration_files/taurob_tracker.lua
configuration_files/transform.lua
configuration_files/visualize_pbstream.lua
launch/backpack_2d.launch.py
launch/backpack_3d.launch.py
launch/demo_backpack_2d.launch.py
launch/demo_backpack_3d.launch.py
launch/demo_backpack_2d_localization.launch.py
launch/demo_backpack_3d_localization.launch.py
launch/demo_revo_lds.launch.py
launch/demo_pr2.launch
launch/demo_taurob_tracker.launch.py
launch/taurob_tracker.launch.py
launch/offline_node.launch.py
launch/offline_backpack_2d.launch.py
launch/offline_backpack_3d.launch.py
launch/offline_mir_100_rviz.launch.py
launch/visualize_pbstream.launch.py
launch/assets_writer_backpack_2d.launch.py
launch/assets_writer_backpack_3d.launch.py
launch/assets_writer_ros_map.launch.py
launch/grpc_demo_backpack_2d.launch
launch/grpc_demo_backpack_2d_localization.launch
urdf/backpack_2d.urdf
urdf/backpack_3d.urdf
urdf/mir-100.urdf
```
