# src/urdf_reader.cpp

`urdf_reader.cpp` implements the `ReadUrdf` helper declared in
`include/cartographer_ros/urdf_reader.h`.

## ReadUrdf

`ReadUrdf(urdf_filename)`:

1. Opens the given URDF file with `urdf::parseURDFFile`.
2. If the file cannot be opened or parsed, logs an error (`RCLCPP_ERROR`)
   and returns a null `urdf::ModelInterfaceSharedPtr`.
3. Otherwise returns the parsed robot model.

## Returned Model

The returned `urdf::ModelInterfaceSharedPtr` exposes:

- `getRootLink()` / `getLink()` — the link frames of the robot.
- `getJoint()` — the joints, whose fixed transforms define the kinematic tree
  between the robot's frames.

## Usage

The `Node` and `OfflineNode` constructors (in `node.cpp` and `offline_node.cpp`)
call `ReadUrdf` with `TrajectoryOptions::urdf_filename` and use the resulting
model to seed the `tf2_ros::Buffer` with the fixed transforms. This lets the
`TfBridge` resolve the transforms between e.g. `base_link`, the IMU frame,
and the laser frame without a running `robot_state_publisher`.
