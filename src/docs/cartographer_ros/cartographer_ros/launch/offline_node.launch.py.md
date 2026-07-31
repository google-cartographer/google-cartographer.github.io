# launch/offline_node.launch.py

`offline_node.launch.py` is the generic ROS 2 launch file for offline SLAM
with `cartographer_offline_node`.

## Launch Arguments

- `bag_filenames` — the bag file(s) to replay (required).
- `no_rviz` — if true, do not start RViz (default `false`).
- `rviz_config` — the RViz config file (default `demo_2d.rviz`).
- `configuration_directory` — the Lua configuration directory.
- `configuration_basenames` — the Lua configuration basename(s).
- `urdf_filenames` — the URDF file(s) for the fixed transforms.

## Nodes

- **`cartographer_offline_node`** — the offline SLAM node, started with
  `-configuration_directory`, `-configuration_basenames`, `-urdf_filenames`,
  and `-bag_filenames` passed through from the launch arguments, plus
  `use_sim_time: true`.
- **`cartographer_occupancy_grid_node`** — publishes the resulting 2D
  occupancy grid at 0.05 m resolution (so the finished map can be viewed as
  a cost map).
- **`rviz2`** — started unless `no_rviz` is true, using the configured RViz
  config.

## Usage

```sh
ros2 launch cartographer_ros offline_node.launch.py \
  bag_filenames:=/path/to.bag
```

The `offline_backpack_2d.launch.py` and `offline_backpack_3d.launch.py`
files wrap this generic launch with the backpack defaults and topic
remappings.
