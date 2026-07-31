# offline_node.h

`offline_node.h` declares the `OfflineNode` class, which drives Cartographer
from recorded ROS 2 bag files instead of live topics. It is implemented in
`src/offline_node.cpp`.

## Purpose

`OfflineNode` replays one or more ROS 2 bag files through a `Node` instance,
reconstructing the same pipeline that would run online. This is used to build
a pose graph from recorded data without a live robot, and is the engine behind
the `cartographer_offline_node` executable and the `offline_node.launch.py`
launch file.

## Key API

The header declares `OfflineNode` with:

- **`Run(const std::vector<std::string>& bag_filenames, const std::string& map_builder_config, const std::string& lua_config_dir, const std::string& urdf_filename)`** — the static entry point that executes an offline mapping run over the given bag files. It sets up the `NodeOptions` and `TrajectoryOptions` from the Lua configuration, constructs the `Node`, replays each bag, and finishes the trajectory.
- **`OfflineNode` / `~OfflineNode`** — the constructor receives the `NodeOptions`, the `MapBuilderBridge`, the tf buffer, and a `std::unordered_map<std::string, std::string>` of topic-remapping pairs; the destructor tears down the node.
- **`GetMapBuilder`** — returns the underlying map builder interface.

## Behavior

The class works by:

1. Constructing a `Node` with the options loaded from the Lua configuration.
2. For each bag file, opening a `rosbag2_cpp::Reader`, and reading all
   `sensor_msgs` messages matching the configured topics (laser scans, point
   clouds, imu, odometry, landmarks).
3. Delivering each message to the `Node`'s sensor handlers at the correct
   simulated time (`use_sim_time` is enabled), using the `PlayableBag`
   abstraction in `playable_bag.h`.
4. Supporting topic remapping (e.g. renaming `scan` to `horizontal_laser_2d`)
   so bags recorded under different topic names can be replayed unchanged.
5. Finishing the trajectory and running the final optimization when all bags
   are consumed.

The offline node shares the `Node` class with the online node, so the
documentation in `node.h` and `map_builder_bridge.h` applies here as well.
