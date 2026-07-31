# src/node.cpp

`node.cpp` implements the `Node` class declared in
`include/cartographer_ros/node.h`. It is the largest and most central source
file in the package.

## Overview

This file wires a ROS 2 node around Cartographer's `MapBuilder`:

- It registers all topic subscriptions (scans, point clouds, IMU, odometry,
  landmarks) whose names come from `NodeOptions` and the Lua configuration.
- It registers the publishers for the submap list, trajectory node list,
  landmark poses, and pose-graph constraints.
- It manages the lifecycle of trajectories (start, finish, freeze) and the
  publish loops (submap list, tracked pose, trajectory data).

## Sensor Subscription Setup

`Node` uses an internal `SubscriberState` per trajectory that groups the
sensor subscriptions created for that trajectory. For each sensor type the
code:

- Builds the topic name from the sensor id (e.g. `laser_scan`,
  `point_cloud`, `imu`, `odometry`, `landmarks`).
- Creates the `rclcpp::Subscription` for that topic with the appropriate
  callback.
- Records the subscription so it can be cancelled when the trajectory is
  finished or frozen.

The callbacks validate the sensor id against the trajectory's expected
`SensorId` set and then delegate to `MapBuilderBridge::Handle*Message`.

## Trajectory Lifecycle

- `StartTrajectoryWithDefaultTopics` starts a trajectory using the
  configuration's default topics and registers the expected sensor ids from
  the `TrajectoryOptions`.
- `FinishTrajectory` calls `map_builder_bridge_->FinishTrajectory`, cancels
  the trajectory's subscriptions, and records the finished id.
- State loading (`LoadState`) and serialization (`SerializeState`) are
  delegated to the map builder bridge.
- `RunFinalOptimization` triggers the final pose-graph optimization.

## Publishing Loops

The node runs periodic timers:

- **Submap list timer** — every `submap_publish_period_sec` calls
  `MapBuilderBridge::GetSubmapList` and publishes the `SubmapList` message.
- **Pose timer** — publishes the tracked pose in the odometry frame
  (from the TF tree) on the `tracked_pose` topic.
- **Trajectory timer** — publishes the trajectory node list, landmark poses,
  and constraints for visualization.

These timer callbacks use `rclcpp`'s `create_wall_timer`.

## TF Handling

The node owns a `tf2_ros::Buffer` and a `TfBridge`. At construction it
optionally seeds the buffer with the fixed transforms from the URDF file
specified in `TrajectoryOptions::urdf_filename` (via `urdf_reader.h`), so
`LookupToTracking` works without a live `robot_state_publisher`.

## Metrics

When `NodeOptions::collect_metrics` is true, the node constructs a
`metrics::FamilyFactory` and a `cartographer::common::Histogram` to measure
the time between consecutive sensor messages, and registers a `ReadMetrics`
service that returns the current metrics.

## Offline Support

The same `Node` class is reused by `OfflineNode`; the sensor handlers are
called directly by the bag replay code instead of by subscriptions. The
node's `GetMapBuilderBridge` accessor lets the offline node drive the map
builder directly.
