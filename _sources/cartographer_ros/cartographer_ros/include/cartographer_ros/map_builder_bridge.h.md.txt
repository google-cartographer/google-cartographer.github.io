# map_builder_bridge.h

`map_builder_bridge.h` declares the `MapBuilderBridge` class, which wraps
Cartographer's `MapBuilder` and exposes it to ROS. It is implemented in
`src/map_builder_bridge.cpp`.

## Purpose

`MapBuilderBridge` is the translation layer between the ROS-facing `Node`
class and Cartographer's map builder. It owns the `MapBuilderInterface`, runs
the pose-graph and submap operations, and converts Cartographer's internal
state (submaps, trajectories, constraints) into the ROS message types
published by the node.

## Key API

The header declares:

- **Constructor**: `MapBuilderBridge(const NodeOptions&, std::unique_ptr<cartographer::mapping::MapBuilderInterface>, tf2_ros::Buffer*, const bool collect_metrics)`.
- **`AddTrajectory(const std::set<SensorId>&, const TrajectoryOptions&)`** — starts a new trajectory in the map builder and returns its id, registering the expected sensor ids.
- **`FinishTrajectory(const int)`** — finishes a trajectory.
- **`RunFinalOptimization()`** — runs the final pose-graph optimization.
- **`SerializeState(std::ostream&)`** — serializes the pose graph to a stream (used to write `.pbstream` files).
- **`LoadState(const std::string&, const bool load_frozen_state)`** — loads a previously serialized pose graph.
- **`GetTrajectoryNodePoses()` / `GetLandmarkPoses()` / `GetConstraints()`** — return the pose-graph state for visualization.
- **`HandleLaserScanMessage(...)` / `HandlePointCloud2Message(...)` / `HandleImuMessage(...)` / `HandleOdometryMessage(...)` / `HandleLandmarkMessage(...)`** — feed ROS sensor messages into Cartographer's trajectory builders.
- **`GetSubmapList()` / `GetSubmap(...)`** — return the current submap list and individual submap data as ROS messages.
- **`SensorId` helpers** — methods to convert topic names to Cartographer `SensorId` entries (`SetTrajectoryId` / `ToSensorId` / `ToTrajectoryId`).

## Message Types

The bridge builds the Cartographer ROS message types published on the node's
topics:

- `cartographer_ros_msgs::SubmapList` and `SubmapEntry` for the submap list.
- `cartographer_ros_msgs::SubmapTexture` for submap textures.
- `cartographer_ros_msgs::TrajectoryNodeList` for trajectory nodes.
- `cartographer_ros_msgs::LandmarkList` for landmarks.
- `cartographer_ros_msgs::ConstraintList` for pose-graph constraints.
- `geometry_msgs::PoseStamped` / `nav_msgs::Odometry` for the tracked pose.

## Relationship to Other Classes

`Node` owns a `MapBuilderBridge`. The sensor handlers in `Node` delegate to
the corresponding `MapBuilderBridge::Handle*Message` methods, and the
publisher callbacks read the bridge's state. The offline node constructs the
bridge directly and replays bag messages through it. This class is described
in full in `src/map_builder_bridge.cpp`.
