---
title: ROS API reference
nav_order: 5
has_children: true
has_toc: false
---

# ROS API reference

`cartographer_ros` installs seven executables:

| Executable | Type | Purpose |
|:--|:--|:--|
| [`cartographer_node`](cartographer-node.md) | node | Live SLAM and localization |
| [`cartographer_occupancy_grid_node`](occupancy-grid-node.md) | node | Turns submaps into an occupancy grid |
| [`cartographer_offline_node`](offline-node.md) | node | SLAM on bags, as fast as possible |
| [`cartographer_pbstream_map_publisher`](cli-tools.md#cartographer_pbstream_map_publisher) | node | Publishes a saved map |
| [`cartographer_pbstream_to_ros_map`](cli-tools.md#cartographer_pbstream_to_ros_map) | tool | Converts a saved map to `.pgm` and `.yaml` |
| [`cartographer_assets_writer`](cli-tools.md#cartographer_assets_writer) | tool | Makes point clouds, images and maps from a bag |
| [`cartographer_rosbag_validate`](cli-tools.md#cartographer_rosbag_validate) | tool | Checks a bag for problems |

See also [Launch files](launch-files.md) and [Messages and services](messages.md).

## Command-line flags

The executables take their settings as [gflags](https://gflags.github.io/gflags/) command-line flags, not as ROS parameters. ROS arguments go after `--ros-args`, and the flags before it:

```bash
ros2 run cartographer_ros cartographer_node \
  -configuration_directory ~/config -configuration_basename my_robot.lua \
  --ros-args -r scan:=/front/scan -p use_sim_time:=true
```

- One or two dashes, and a space or `=`, all work: `-resolution 0.05` is the same as `--resolution=0.05`.
- **Boolean flags** must be written `-flag`, `-flag=true`, `-flag=false` or `-noflag`. With a space, as in `-flag false`, the flag becomes **true** and the word `false` is ignored.
- **Misspelled flags are ignored silently.** If a flag seems to have no effect, check its spelling with `--help`.
- `--help` lists all flags, for example `ros2 run cartographer_ros cartographer_node --help`.
- `~` is only expanded by the shell when a word starts with it. Use `$HOME` in service calls and after commas.

## Logging

Cartographer logs through glog. The four nodes also pass every message on to ROS logging, under the logger name `cartographer logger`. All executables write log files to `/tmp` as well, for example `/tmp/cartographer_node.INFO`. These standard glog flags are useful:

| Flag | Effect |
|:--|:--|
| `-minloglevel 1` | Only warnings and errors (0 = info, 1 = warning, 2 = error) |
| `-log_dir <directory>` | Write the log files elsewhere |

A failed check prints a line starting with `F` and a stack trace, and aborts the process. The first `F…` line tells you what went wrong. [Troubleshooting](troubleshooting.md) lists the common ones.

*Source: `CMakeLists.txt`, `src/*_main.cpp`, `src/offline_node.cpp`, `src/ros_log_sink.cpp`.*
