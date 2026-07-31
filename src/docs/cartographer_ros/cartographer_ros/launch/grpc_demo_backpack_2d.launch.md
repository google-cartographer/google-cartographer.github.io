# launch/grpc_demo_backpack_2d.launch

`grpc_demo_backpack_2d.launch` is a legacy ROS 1 launch file that
demonstrates 2D SLAM with the Cartographer gRPC split: the mapping runs on a
gRPC server while a lightweight client node streams the sensor data.

## Purpose

This file starts the client half of the gRPC architecture described in
`src/cartographer_grpc/node_grpc_main.cpp`. The server
(`cartographer_grpc_server`) runs the heavy map-builder computation; the
client (`cartographer_grpc_node`) runs on the robot and forwards sensor data.

## Nodes

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_2d.urdf` (set as `robot_description`).
- **`cartographer_grpc_server.sh`** — starts the gRPC server with
  `-configuration_basename backpack_2d_server.lua`.
- **`cartographer_grpc_node`** — the client node with `-client_id CLIENT_ID`
  and `-configuration_basename backpack_2d.lua`, remapping `echoes` →
  `horizontal_laser_2d`.
- **`playbag`** — plays the given `bag_filename` with `--clock`.
- **`rviz`** — opens `configuration_files/demo_2d.rviz`.

## Usage

```sh
roslaunch cartographer_ros grpc_demo_backpack_2d.launch \
  bag_filename:=/path/to/backpack_2d.bag
```

Note: this file uses ROS 1 syntax; the ROS 2 launch files are the `.launch.py`
files above.
