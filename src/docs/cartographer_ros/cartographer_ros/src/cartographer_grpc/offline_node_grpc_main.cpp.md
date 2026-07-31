# src/cartographer_grpc/offline_node_grpc_main.cpp

`offline_node_grpc_main.cpp` is the entry point for the
`cartographer_grpc_offline_node` executable, which runs an offline mapping
job against a Cartographer gRPC server.

## Purpose

This is the offline counterpart of `node_grpc_main.cpp`. Instead of taking
sensor data from live ROS topics, it replays one or more bag files and
streams the measurements to the gRPC server, which builds the pose graph.
This keeps the bag replay local while the SLAM computation runs on the
server.

## Flags

The executable parses:

- `-server_address` — the gRPC server's address.
- `-client_id` — the client identifier.
- `-configuration_directory` / `-configuration_basenames` — the Lua configs.
- `-bag_filenames` — the bag files to replay.
- `-urdf_filenames` — the URDF robot models.

## Startup Sequence

1. Parse the flags and install the `RosLogSink`.
2. Create a gRPC channel to the server.
3. Construct the offline SLAM client.
4. Run `OfflineNode` (see `offline_node.cpp`) against the gRPC-backed map
   builder, replaying each bag through the sensor bridge.
5. When replay is done, finish the trajectory and run the final optimization
   on the server.

The node is intended to be started by the server operator (via the
`cartographer_grpc` package's offline scripts) rather than by the launch
files in this package.
