---
title: Launch files
parent: ROS API reference
nav_order: 6
---

# Launch files

These are the ported launch files. Start one with `ros2 launch cartographer_ros <file> argument:=value`. For your own robot, [write your own](robot-2d.md#launch-file) rather than editing these.

| File | Starts | Required arguments | Optional arguments (default) |
|:--|:--|:--|:--|
| `backpack_2d.launch.py`, `backpack_3d.launch.py` | SLAM node, occupancy grid node, robot state publisher | | `use_sim_time` (`False`) |
| `demo_backpack_2d.launch.py`, `demo_backpack_3d.launch.py` | The above, plus RViz and bag playback | `bag_filename` | |
| `demo_backpack_2d_localization.launch.py`, `demo_backpack_3d_localization.launch.py` | Pure localization, RViz and bag playback | `load_state_filename`, `bag_filename` | |
| `demo_revo_lds.launch.py` | SLAM for the Revo LDS bag, RViz and playback | `bag_filename` | |
| `taurob_tracker.launch.py` | SLAM node and occupancy grid node | | `use_sim_time` (`False`) |
| `demo_taurob_tracker.launch.py` | The above, plus RViz and playback | `bag_filename` | |
| `offline_node.launch.py` | Offline node, occupancy grid node and RViz | `bag_filenames`, `no_rviz`, `rviz_config`, `configuration_directory`, `configuration_basenames`, `urdf_filenames` | |
| `offline_backpack_2d.launch.py`, `offline_backpack_3d.launch.py` | `offline_node.launch.py` with the backpack settings | `bag_filenames` | `no_rviz` (`false`), `rviz_config`, `configuration_directory`, `configuration_basenames`, `urdf_filenames` |
| `offline_mir_100_rviz.launch.py` | Offline node and RViz for the landmark demo | `bag_filename` | `no_rviz` (`False`), `keep_running` (`False`, but [always true](demo-bags.md#landmark-demo)) |
| `visualize_pbstream.launch.py` | Loads a `.pbstream` and shows it in RViz | `pbstream_filename` | |
| `assets_writer_backpack_2d.launch.py`, `assets_writer_backpack_3d.launch.py` | Assets writer with the backpack pipelines | `bag_filenames`, `pose_graph_filename` | `configuration_directory`, `config_file`, `urdf_filename` |
| `assets_writer_ros_map.launch.py` | Assets writer, making a `.pgm` map | `bag_filenames`, `pose_graph_filename` | `urdf_filename` |

Things to know:

- They pass [`resolution` as a parameter](occupancy-grid-node.md#the-resolution-parameter-does-nothing), which has no effect.
- The `demo_…` and `offline_…` files need `rviz2` and `cartographer_rviz`, and the demos need `ros2 bag`. The package doesn't declare these dependencies.
- With `no_rviz:=true`, the offline launch files keep running after the offline node has finished, because the occupancy grid node is still active. Stop them with Ctrl-C once you see `cartographer_offline_node… process has finished cleanly`.
- `visualize_pbstream.launch.py` loads the 2D configuration, so it only works with 2D maps.

Three more files in the same directory end in `.launch`. They are ROS 1 files and [don't work](not-ported.md).

*Source: `launch/`.*
