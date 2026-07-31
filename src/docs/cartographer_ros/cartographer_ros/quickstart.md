# Quickstart

This page describes how to build, install, and use `cartographer_ros` on a
ROS 2 system. The package is a standard `ament_cmake` package, so building it
works like any other ROS 2 package that has been added to a workspace.

## Dependencies

The package requires the following, as declared in `package.xml`:

- **ROS 2 base**: `rclcpp`, `rclcpp_lifecycle`, `geometry_msgs`,
  `nav_msgs`, `sensor_msgs`, `tf2`, `tf2_ros`, `tf2_eigen`, `visualization_msgs`.
- **ROS bag**: `rosbag2_cpp` (for offline processing of bag files).
- **Cartographer**: the `cartographer` library itself, built as a ROS 2
  package (`cartographer` from `~/CARTOGRAPHER/cartographer`).
- **Message package**: `cartographer_ros_msgs`, which defines the custom
  message types used by these nodes.
- **System libraries**: `PCL` (Point Cloud Library), `gflags`, `glog`,
  `Eigen3`, `Protobuf`.

## Building

Add both the `cartographer` and `cartographer_ros` packages to your ROS 2
workspace, then build:

```sh
mkdir -p cartographer_ws/src
# ... place cartographer and cartographer_ros sources in cartographer_ws/src ...
cd cartographer_ws
colcon build --packages-up-to cartographer_ros
source install/setup.bash
```

Building `cartographer_ros` compiles the node libraries and all executables
listed in the [overview](overview.md), including `cartographer_node`,
`cartographer_occupancy_grid_node`, `cartographer_offline_node`,
`cartographer_assets_writer`, and the pbstream utilities.

## Running the Online Node

The simplest way to run online SLAM is to use a launch file:

```sh
ros2 launch cartographer_ros backpack_2d.launch.py
```

This starts `cartographer_node` with the `backpack_2d.lua` configuration and
`robot_state_publisher` with the `backpack_2d.urdf` model. The node waits for
sensor data on the topics declared in the configuration (`scan`,
`imu_data`, `odom`), then builds a map and publishes it for visualization in
RViz (`demo_2d.rviz`).

For 3D SLAM, use:

```sh
ros2 launch cartographer_ros backpack_3d.launch.py
```

## Running from a Bag File (Offline)

To replay recorded data through the offline node, use the generic offline
launch file:

```sh
ros2 launch cartographer_ros offline_node.launch.py \
  bag_filenames:=/path/to/your.bag \
  configuration_directory:=/path/to/configuration_files \
  configuration_basenames:=backpack_2d.lua \
  urdf_filenames:=/path/to/backpack_2d.urdf
```

A ready-made example that replays a Mir-100 robot bag with the
`mir-100-mapping.lua` configuration is:

```sh
ros2 launch cartographer_ros offline_mir_100_rviz.launch.py \
  bag_filename:=/path/to/mir100.bag
```

## Post-Processing a Pose Graph

After a mapping run, Cartographer can write a serialized pose graph
(`.pbstream` file). To turn that pose graph into assets (point clouds, maps),
run the assets writer:

```sh
ros2 launch cartographer_ros assets_writer_backpack_2d.launch.py \
  bag_filenames:=/path/to/your.bag \
  pose_graph_filename:=/path/to/your.pbstream
```

To publish a saved pose graph as live ROS topics for inspection, run the
pbstream map publisher:

```sh
ros2 launch cartographer_ros visualize_pbstream.launch.py \
  pbstream_filename:=/path/to/your.pbstream
```

To convert a `.pbstream` to a static occupancy-grid map on disk:

```sh
ros2 run cartographer_ros cartographer_pbstream_to_ros_map \
  -pbstream_filename /path/to/your.pbstream \
  -map_filestem /tmp/map
```

## Validating Bag Files

Before a long offline run, verify that a bag contains everything Cartographer
needs for a given configuration:

```sh
ros2 run cartographer_ros cartographer_rosbag_validate \
  -bag_filename /path/to/your.bag \
  -configuration_directory /path/to/configuration_files \
  -configuration_basename backpack_2d.lua
```

## Node Topics

The `cartographer_node` (and its offline variants) use these conventions:

- **Subscribed** (configurable via Lua `*_topic` options): scan topic(s),
  `imu_data`, `odom`, landmarks, and point-cloud topics.
- **Published**: `scan_matched_points2`, `submap_list`, `submap_*`,
  `trajectory_node_list`, `landmarks`, `map` (when the occupancy grid node is
  active), and `tracked_pose` on the `tf` / `tf_static` transforms.

See the per-file documentation pages under `launch/` and `configuration_files/`
for the exact defaults used by each launch configuration.
