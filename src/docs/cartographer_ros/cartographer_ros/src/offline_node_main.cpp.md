# src/offline_node_main.cpp

`offline_node_main.cpp` is the entry point for the `cartographer_offline_node`
executable, which processes one or more ROS 2 bag files into a pose graph.

## Flags

The executable parses these gflags:

- `-configuration_directory` — directory of the Lua configuration files.
- `-configuration_basenames` — comma-separated list of Lua configuration
  basenames (one per trajectory).
- `-urdf_filenames` — comma-separated list of URDF files (one per
  configuration).
- `-bag_filenames` — comma-separated list of ROS 2 bag files to replay.
- `-use_bag_transforms` — if true, TF messages in the bag are replayed into
  the tf buffer instead of using the URDF-seeded transforms (default false).
- `-keep_running` — if true, the node keeps running after the bags are
  consumed instead of finishing the trajectory immediately.
- `-output_pbstream` — if given, the finished pose graph is serialized to
  this `.pbstream` file.

## Startup Sequence

1. Parse flags and install the `RosLogSink`.
2. Check the Cartographer protobuf version.
3. Build `NodeOptions` and `TrajectoryOptions` for each configuration
   basename.
4. Create the `tf2_ros::Buffer`, seed it from the URDF (or from the bag's TF
   messages when `-use_bag_transforms` is set).
5. Construct the `OfflineNode` and call `Run` with the bag files.
6. If `-output_pbstream` is set, serialize the resulting pose graph.

## Output

The primary output is the finished pose graph. Without `-output_pbstream`,
the node relies on the caller (e.g. a launch file) to run the assets writer
on the resulting state.
