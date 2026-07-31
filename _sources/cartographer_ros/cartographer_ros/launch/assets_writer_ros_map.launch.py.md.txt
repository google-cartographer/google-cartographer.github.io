# launch/assets_writer_ros_map.launch.py

`assets_writer_ros_map.launch.py` runs the assets writer to produce only a
ROS map from a finished pose graph.

## Launch Arguments

- `urdf_filename` — default `urdf/backpack_2d.urdf`.
- `bag_filenames` — the bag file(s) to replay (required).
- `pose_graph_filename` — the `.pbstream` pose graph to post-process
  (required).

## Nodes

- **`cartographer_assets_writer`** — started with
  `-configuration_basename assets_writer_ros_map.lua`, `-urdf_filename`,
  `-bag_filenames`, and `-pose_graph_filename`, with `use_sim_time: false`.

## Usage

```sh
ros2 launch cartographer_ros assets_writer_ros_map.launch.py \
  bag_filenames:=/path/to.bag \
  pose_graph_filename:=/path/to/map.pbstream
```

This writes the `<stem>.pgm` and `<stem>.yaml` ROS map files (per
`assets_writer_ros_map.lua`) in the current directory.
