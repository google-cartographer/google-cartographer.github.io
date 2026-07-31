# src/offline_node.cpp

`offline_node.cpp` implements the `OfflineNode` class declared in
`include/cartographer_ros/offline_node.h`.

## Run

`OfflineNode::Run(bag_filenames, map_builder_config, lua_config_dir,
urdf_filename)`:

1. Loads the `NodeOptions` and `TrajectoryOptions` from the Lua configuration
   (using the `LoadOptions` / `CreateTrajectoryOptions` helpers).
2. Constructs a `tf2_ros::Buffer` and seeds it with the fixed transforms from
   the URDF file.
3. Constructs a `MapBuilderBridge` and an `OfflineNode`.
4. For each bag file, opens it with a `PlayableBag` and replays its messages
   into the node's sensor handlers, sleeping between messages so the replay
   proceeds in simulated time order.
5. When all bags are consumed, finishes the trajectory and runs the final
   pose-graph optimization.
6. Returns the map builder so the caller can serialize the result.

## Sensor Message Delivery

The `PlayableBag` callback deserializes each message and dispatches it by
topic:

- Laser-scan topics → `map_builder_bridge_.HandleLaserScanMessage`.
- Point-cloud topics → `map_builder_bridge_.HandlePointCloud2Message`.
- IMU / odometry / landmark topics → the corresponding handlers.

Topic remapping (from the `NodeOptions::topics` and the extra remap map
passed to the constructor) is applied by the `PlayableBag`, so a bag recorded
under `horizontal_laser_2d` can be fed to a configuration expecting `scan`.

## Finishing

`FinishTrajectory` and `RunFinalOptimization` are called after replay so the
pose graph is complete. The `OfflineNode` uses simulated time
(`use_sim_time: true`), so messages are delivered in their recorded order
regardless of wall-clock time.

## Executables

The `cartographer_offline_node` executable (`offline_node_main.cpp`) and the
gRPC offline variant (`cartographer_grpc/offline_node_grpc_main.cpp`) both
drive this class.
