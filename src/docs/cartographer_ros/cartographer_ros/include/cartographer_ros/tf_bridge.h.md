# tf_bridge.h

`tf_bridge.h` declares the `TfBridge` class, which converts ROS transforms
into Cartographer's rigid transforms and performs frame lookups. It is
implemented in `src/tf_bridge.cpp`.

## Purpose

Cartographer works in its own tracking, local, and map frames. `TfBridge`
translates between the ROS TF tree (accessed through a `tf2_ros::Buffer`) and
Cartographer's `cartographer::transform::Rigid3d` / `Rigid2d` types, so that
sensor data expressed in ROS frames can be transformed into the tracking frame
before it is fed to Cartographer.

## Key API

The header declares:

- **Constructor**: `TfBridge(const std::string& tracking_frame, const double lookup_transform_timeout_sec, tf2_ros::Buffer* tf_buffer, const bool ignore_tf_to_optimize_pose = false)`.
- **`LookupToTracking(const std::string& from_frame, const common::Time& time)`** — looks up the transform from `from_frame` to the tracking frame at a given time and returns it as a `cartographer::transform::Rigid3d`.
- **`LookupToTracking(const std::string& from_frame, const common::Time& time, cartographer::transform::Rigid3d* transform)`** — overload that stores the result in an output parameter.
- **`TransformToPose(const cartographer::transform::Rigid3d&, const std::string& from_frame, const common::Time& time)`** — converts a `Rigid3d` in a given frame into a `geometry_msgs::msg::PoseStamped` in the tracking frame.

## Behavior

The class uses `tf2_ros::Buffer::lookupTransform` to resolve transforms. When
`ignore_tf_to_optimize_pose` is set, the bridge returns the identity transform
(for bag replay without a live TF tree). If a lookup fails, it logs an error
and returns an identity transform, which the sensor handlers treat as a
missing measurement.

The `TfBridge` is owned by `Node` and passed to the `SensorBridge` and the
`MapBuilderBridge`, which rely on it for every frame transform performed
during sensor handling.
