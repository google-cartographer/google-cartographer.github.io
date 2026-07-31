# src/cartographer_grpc/node_grpc_main.cpp

`node_grpc_main.cpp` is the entry point for the `cartographer_grpc_node`
executable, which runs the online SLAM node connected to a Cartographer
gRPC server.

## Purpose

The gRPC variant of the Cartographer ROS integration splits the SLAM backend
into a separate server process (`cartographer_grpc_server`). The
`cartographer_grpc_node` runs on the robot, collects sensor data, and streams
it over gRPC to the server, which performs the actual mapping. This allows
the heavy computation to run off-robot.

## Flags

The executable parses:

- `-server_address` — the gRPC server's address (default `localhost:50051`).
- `-client_id` — a unique identifier for this client on the server.
- `-configuration_directory` / `-configuration_basename` — the Lua config.
- `-urdf_filename` — the URDF robot model.

## Startup Sequence

1. Parse the flags and install the `RosLogSink`.
2. Create a gRPC channel to `-server_address`.
3. Construct the SLAM client that streams sensor data to the server.
4. Run the same `Node` class as the standalone node, but with the map
   builder bridge backed by the gRPC client instead of a local `MapBuilder`.
5. Spin the ROS 2 node; sensor messages are forwarded to the server over
   gRPC, and the server's results are received back and published locally.

## Relationship

The server side is provided by the separate `cartographer_grpc` package
(`cartographer_grpc/server.cpp`); this node is the client half. The
`grpc_demo_backpack_2d.launch` and
`grpc_demo_backpack_2d_localization.launch` launch files start both halves
for a demo.
