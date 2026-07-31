# launch/grpc_demo_backpack_2d_localization.launch

`grpc_demo_backpack_2d_localization.launch` is a legacy ROS 1 launch file
that demonstrates 2D localization with the Cartographer gRPC split: the
robot localizes against a map loaded on the gRPC server.

## Purpose

This is the localization variant of `grpc_demo_backpack_2d.launch`. The
client node starts a localization trajectory against a map provided via
`map_filename`, while the server runs the pose-graph computation.

## Nodes

- **`robot_state_publisher`** — publishes the TF tree from
  `urdf/backpack_2d.urdf`.
- **`cartographer_grpc_node`** — the client node with `-client_id CLIENT_ID`,
  `-configuration_basename backpack_2d.lua`, and
  `-map_filename <map_filename>`; remaps `echoes` → `horizontal_laser_2d`.
- **`playbag`** — plays the given `bag_filename` with `--clock`.
- **`rviz`** — opens `configuration_files/demo_2d.rviz`.

## Usage

```sh
roslaunch cartographer_ros grpc_demo_backpack_2d_localization.launch \
  bag_filename:=/path/to/localization.bag \
  map_filename:=/path/to/map.pbstream
```

Note: this file uses ROS 1 syntax; the ROS 2 launch files are the `.launch.py`
files above.
