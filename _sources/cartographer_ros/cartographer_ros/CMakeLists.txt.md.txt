# CMakeLists.txt

The top-level `CMakeLists.txt` defines how `cartographer_ros` is built as a
ROS 2 `ament_cmake` package. It declares the C++ libraries, node executables,
test targets, and the installation rules for the configuration, launch, and
URDF files shipped with the package.

## Package Setup

The file starts with the standard ROS 2 boilerplate:

- `cmake_minimum_required(VERSION 3.5)`
- `project(cartographer_ros)`
- `set(CMAKE_CXX_STANDARD 17)` — the package uses C++17.
- `find_package(ament_cmake REQUIRED)`

## Dependencies

The file locates all external dependencies with `find_package`:

- **ROS 2 message packages**: `rclcpp`, `geometry_msgs`, `nav_msgs`,
  `sensor_msgs`, `tf2`, `tf2_ros`, `tf2_eigen`, `visualization_msgs`,
  `rosbag2_cpp`, and `rclcpp_lifecycle`.
- **Cartographer message package**: `cartographer_ros_msgs` (defines the
  custom messages used by the nodes).
- **Cartographer library**: `cartographer` (the SLAM library itself).
- **System libraries**: `PCL`, `gflags`, `glog`, `Eigen3`, `Protobuf`.

## Libraries and Executables

The build defines these executables, each linked against the Cartographer
library and the appropriate ROS 2 dependencies:

- `cartographer_node` — from `src/node_main.cpp`; the online SLAM node.
- `cartographer_offline_node` — from `src/offline_node_main.cpp`; processes
  bag files offline.
- `cartographer_occupancy_grid_node` — from
  `src/occupancy_grid_node_main.cpp`; publishes a 2D occupancy grid.
- `cartographer_assets_writer` — from `src/assets_writer_main.cpp`; converts
  a pose graph to assets.
- `cartographer_pbstream_map_publisher` — from
  `src/pbstream_map_publisher_main.cpp`.
- `cartographer_pbstream_to_ros_map` — from
  `src/pbstream_to_ros_map_main.cpp`.
- `cartographer_rosbag_validate` — from `src/rosbag_validate_main.cpp`.

The core shared code is compiled into object libraries (one per logical
module) that the executables link against. These modules map to the header
and source pairs described in the file-by-file documentation:

- `node` — `src/node.cpp` + `include/cartographer_ros/node.h`
- `map_builder_bridge` — `src/map_builder_bridge.cpp` + header
- `sensor_bridge` — `src/sensor_bridge.cpp` + header
- `tf_bridge` — `src/tf_bridge.cpp` + header
- `msg_conversion` — `src/msg_conversion.cpp` + header
- `time_conversion` — `src/time_conversion.cpp` + header
- `offline_node` — `src/offline_node.cpp` + header
- `assets_writer` — `src/assets_writer.cpp` + header
- `ros_map`, `submap`, `playable_bag`, `urdf_reader`, `node_options`,
  `trajectory_options`, `node_constants`, `ros_log_sink`,
  `ros_map_writing_points_processor`, and the `metrics` module.

## Tests

Unit tests are declared for the conversion helpers and the metrics family
factory. Tests that require Google's `gtest` and `gmock` libraries are only
enabled when those libraries are found:

- `configuration_files_test` — checks that every Lua configuration file
  loads and that required options are present.
- `msg_conversion_test` — checks the ROS/Cartographer message conversions.
- `time_conversion_test` — checks the time conversion helpers.
- `metrics_test` — checks the metrics `FamilyFactory` and histogram behavior.

## Installation

The file installs the generated executables and headers, and installs the
runtime data:

- `configuration_files/` — Lua configs and RViz configs.
- `launch/` — launch files.
- `urdf/` — robot model files.

This lets ROS 2 tools such as `FindPackageShare('cartographer_ros')` locate
these files at runtime, which the launch files rely on to resolve paths.
