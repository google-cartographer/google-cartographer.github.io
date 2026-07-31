# configuration_files/backpack_2d_server.lua

`backpack_2d_server.lua` is the 2D configuration used by the Cartographer
gRPC server when running a 2D mapping session.

## Purpose

The gRPC server (`cartographer_grpc` package) accepts mapping jobs from
multiple clients. This configuration describes the map builder and pose-graph
settings the server uses for the 2D mapping session that the
`cartographer_grpc_node` (see `src/cartographer_grpc/node_grpc_main.cpp`)
streams sensor data to.

## Structure

The file defines:

- **`map_builder`**: 2D trajectory builder enabled
  (`use_trajectory_builder_2d = true`), 3D disabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  server-side frame settings.
- **`trajectory_builder_2d`** and **`pose_graph`** options (via
  `transform.lua`).

## Usage

The `grpc_demo_backpack_2d.launch` launch file passes this configuration to
the `cartographer_grpc_server.sh` entry point with
`-configuration_basename backpack_2d_server.lua`. The client node runs with
the regular `backpack_2d.lua` configuration and connects to the server.
