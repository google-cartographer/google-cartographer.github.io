# node.h

`node.h` declares the `Node` class, the central online SLAM node that ties
Cartographer into ROS 2. The class is implemented in `src/node.cpp`.

## Purpose

`Node` is the ROS-facing wrapper around Cartographer's `MapBuilder`. It owns
the sensor subscribers and publishes the SLAM output. The `Node` class:

- Creates a `MapBuilderBridge` that wraps Cartographer's `MapBuilder`.
- Sets up all topic subscriptions and publishers based on the options loaded
  from the Lua configuration.
- Maintains a `tf2_ros::Buffer` and a `TfBridge` to translate between ROS
  transforms and Cartographer's tracking/local frames.
- Handles the lifecycle of each trajectory: starting, finishing, freezing,
  and the associated map-builder states.
- Publishes the trajectory, submap, and map data to ROS topics.

## Key API

The header defines the `Node` class with these public members:

- **Constructor and options**: `Node(const NodeOptions&, std::unique_ptr<cartographer::mapping::MapBuilderInterface>, tf2_ros::Buffer*, const bool collect_metrics = false)`. The constructor is what actually registers the callbacks. A variant constructor takes a `NodeOptions` plus a `MapBuilderBridge` directly.
- **`StartTrajectoryWithDefaultTopics(const TrajectoryOptions&, const std::unordered_set<std::string>& expected_sensor_ids)`** — starts a new trajectory that uses the topic names from the Lua configuration. This is used at startup when `start_trajectory_with_default_topics` is enabled.
- **`FinishTrajectory(const int trajectory_id)`** — finishes a trajectory in the map builder and cancels its subscriptions.
- **`LoadState`** — loads a serialized `.pbstream` pose graph into the map builder (with optional frozen trajectories).
- **`RunFinalOptimization`** — runs the final pose-graph optimization, typically called when finishing a mapping session.
- **`SerializeState`** — writes the current pose graph to a `.pbstream` file.
- **`SetMapBuilder` / `SetMapBuilderBridge`** — accessors used by tests and by the offline node.
- **`GetNodeOptions` / `GetMapBuilderBridge` / `GetTfBridge`** — accessors for the node options, bridge, and TF bridge.

## Internal Members

The header declares the private implementation pieces:

- **Bridge members**: `std::unique_ptr<MapBuilderBridge> map_builder_bridge_`, `std::unique_ptr<TfBridge> tf_bridge_`.
- **Subscriber state**: vectors of `rclcpp::SubscriptionBase::SharedPtr` per sensor type (laser scans, point clouds, imu, odometry, landmarks), and the map-builder `SubscriberState` structure that ties a trajectory id to its sensor subscriptions.
- **Publishers**: `submap_list_publisher_`, `trajectory_node_list_publisher_`, `landmark_poses_list_publisher_`, `constraint_list_publisher_`, and the submap/landmark publishers.
- **Timers**: a `submap_list_publisher_period_` and the `SubmapListPublisherTimer` callback that publishes `SubmapList` messages periodically.
- **TF members**: `tf2_ros::Buffer* const tf_buffer_` and the frame-id options (`map_frame`, `tracking_frame`, `published_frame`, `odom_frame`).
- **Metrics**: an optional `cartographer::common::Histogram` and the `metrics::FamilyFactory` used when `collect_metrics` is true.
- **Supporting state**: `node_handle_`, `spinning_thread_`, mutexes guarding the subscriber and publisher state, and the `TimeToSleep` helpers.

## Lifecycle

`Node` is intended to be run on a dedicated spin. The main loop in
`node_main.cpp` constructs the options, creates the `Node`, and calls
`Spin` (or hands it to a background thread). The `Node` destructor finishes
all running trajectories so that the map builder shuts down cleanly.

This class is the basis for both the real-time `cartographer_node` executable
and the logic exercised by the launch files described under `launch/`.
