# package.xml

The `package.xml` file is the ROS 2 package manifest for `cartographer_ros`.
It declares the package identity, dependencies, and exports required by
`ament_cmake` and the ROS 2 build tooling.

## Package Identity

- **name**: `cartographer_ros`
- **version**: `2.0.0` (the ROS 2 port of Cartographer ROS).
- **description**: describes the package as the ROS 2 integration of
  Cartographer, providing a ROS 2 wrapper around the Cartographer library.
- **maintainer**: listed with the Wyca Robotics and Cartographer author
  email addresses.
- **license**: Apache-2.0 (the whole package is released under the Apache
  License 2.0).

## Format

The manifest uses `format="3"`, which enables the richer dependency
types supported by modern ROS 2 releases (e.g. `<exec_depend>` and
`<test_depend>`).

## Dependencies

The manifest declares three kinds of dependencies:

- **Build dependencies** (`<build_depend>`): the header and library packages
  needed to compile the C++ code, such as `cartographer` and `eigen`.
- **Build-export dependencies** (`<build_export_depend>`): packages whose
  include paths and libraries must propagate to downstream consumers of
  `cartographer_ros` (notably `cartographer_ros_msgs`).
- **Execution dependencies** (`<exec_depend>`): packages needed at runtime,
  including the ROS 2 message packages (`sensor_msgs`, `nav_msgs`,
  `geometry_msgs`, `visualization_msgs`, `tf2`, `tf2_ros`), the bag replay
  support (`rosbag2_cpp`), the Cartographer messages
  (`cartographer_ros_msgs`), and `rviz2` (used by the launch files).

The declared dependencies line up with the `find_package` calls in
`CMakeLists.txt` and with the topics and message types used by the node
sources described in the file-by-file documentation.

## Exports

The manifest exports `build_type` as `ament_cmake`, telling the ROS 2 build
system to use the standard `ament_cmake` build process with the `CMakeLists.txt`
in this directory.
