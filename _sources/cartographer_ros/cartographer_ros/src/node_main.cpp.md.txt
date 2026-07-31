# src/node_main.cpp

`node_main.cpp` is the entry point for the `cartographer_node` executable,
the real-time online SLAM node.

## Purpose

It parses the command-line flags, loads the Cartographer and ROS options from
the Lua configuration, constructs the `Node`, and spins it so that the ROS 2
executor delivers sensor messages to the node's handlers.

## Flags

The executable uses gflags to parse:

- `-configuration_directory` — directory containing the Lua configuration files.
- `-configuration_basename` — the name of the Lua file to load.
- `-urdf_filename` — optional URDF robot model used to seed the TF buffer.
- `-load_state_filename` — optional `.pbstream` pose graph to load at startup.
- `-load_frozen_state` — whether to freeze the loaded state's trajectories.
- `-start_trajectory_with_default_topics` — whether to start the initial trajectory using the configuration's default topics (default true).
- `-collect_metrics` — whether to enable metric collection.

## Startup Sequence

1. Parse the flags with `gflags::ParseCommandLineFlags`.
2. Install the `RosLogSink` so glog output is captured by ROS logging.
3. Check the Cartographer protobuf version with `NodeOptions::CheckVersion`.
4. Build the `NodeOptions` and `TrajectoryOptions` by loading the Lua file
   from `-configuration_directory` / `-configuration_basename` (via
   `LoadOptions` in `node.cpp`).
5. Create a `tf2_ros::Buffer` and construct the `Node`.
6. If `-load_state_filename` is given, load that pose graph into the node.
7. If `-start_trajectory_with_default_topics` is set, call
   `StartTrajectoryWithDefaultTopics` on the first trajectory.
8. Enter the ROS 2 spin loop (`rclcpp::spin`), which runs until the node is
   shut down.

## Exit Behavior

On shutdown, the node's destructor finishes the running trajectories, and
`ROS_WARN`-level messages report any non-finished trajectories before exit.
