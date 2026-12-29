---
title: Not ported from ROS 1
nav_order: 13
---

# Not ported from ROS 1
{: .no_toc }

The `ros2` branch still contains many ROS 1 files. This page lists what does **not** work in ROS 2, so that you don't go looking for it. Something counts as ported here only if `CMakeLists.txt` builds or installs it and the code implements it.

1. TOC
{:toc}

## Commands

| ROS 1 | ROS 2 |
|:--|:--|
| `roslaunch cartographer_ros demo_backpack_2d.launch bag_filename:=x.bag` | `ros2 launch cartographer_ros demo_backpack_2d.launch.py bag_filename:=x` ([convert the bag](demo-bags.md) first) |
| `rosrun cartographer_ros cartographer_node …` | `ros2 run cartographer_ros cartographer_node …` |
| `cartographer_rosbag_validate -bag_filename x.bag` | `ros2 run cartographer_ros cartographer_rosbag_validate -bag_filename x` |
| `rosservice call /finish_trajectory 0` | `ros2 service call /finish_trajectory cartographer_ros_msgs/srv/FinishTrajectory "{trajectory_id: 0}"` |
| `rosservice call /write_state "{filename: …}"` | `ros2 service call /write_state cartographer_ros_msgs/srv/WriteState "{filename: …}"` |
| `rosparam set use_sim_time true` | Set `use_sim_time` separately on each node |
| `rosbag play --clock x.bag` | `ros2 bag play x --clock` |
| `catkin_make_isolated`, `wstool` | [`colcon build`](installation.md#build-from-source) |

## Missing features

| Feature | State | What to use instead |
|:--|:--|:--|
| gRPC nodes (`cartographer_grpc_node`, `cartographer_grpc_offline_node`) and `cartographer_grpc_server.sh` | Commented out in `CMakeLists.txt` | Nothing. Run SLAM on one computer; topics can come from others over ROS 2. |
| `grpc_demo_backpack_2d.launch`, `grpc_demo_backpack_2d_localization.launch` | ROS 1 launch files | `demo_backpack_2d.launch.py`, `demo_backpack_2d_localization.launch.py` |
| `demo_pr2.launch` | ROS 1 launch file. `pr2.lua` is installed. | Write a launch file that uses `pr2.lua`. The bag also needs the old `map` and `odom_combined` transforms removed. |
| `cartographer_dev_pbstream_trajectories_to_rosbag` | Not built | The [`trajectory_query`](messages.md#trajectoryquery) service |
| `cartographer_dev_rosbag_publisher` | Not built | `ros2 bag play` |
| `cartographer_dev_trajectory_comparison` | Not built | The core library's [evaluation tools](tuning.md#measuring-local-slam) |
| `tf_remove_frames.py`, `remove_leading_slashes.py`, `scripts/dev/` | ROS 1 scripts, not installed | Remove slashes [with this script](troubleshooting.md#frame-names-with-a-leading-slash) |
| Warning about topics without a publisher | The function is empty | `ros2 node info /cartographer_node` |
| `-occupancy_grid_topic` | Accepted but [ignored](occupancy-grid-node.md#command-line-flags) | `--ros-args -r map:=other_name` |
| Unit tests | Not built | |

## Changed behavior

- **Bags** are ROS 2 bags, given by directory. ROS 1 `.bag` files can't be read.
- **Remapping in the offline node** is [reversed](offline-node.md#remapping) compared with the online node.
- **`map`** is published with transient-local durability, which replaces ROS 1's latching.

## Files to ignore

`docs/`, `scripts/`, `Dockerfile.*`, `cartographer_ros.rosinstall`, `.travis.yml`, `azure-pipelines.yml` and `README.rst` in the repository describe ROS 1 with Kinetic, Melodic and Noetic. The [Read the Docs site](https://google-cartographer-ros.readthedocs.io/) does too, as does the repository [cartographer-project/cartographer_ros](https://github.com/cartographer-project/cartographer_ros).

*Source: `CMakeLists.txt`, `launch/`, `scripts/`, `src/node.cpp` (`MaybeWarnAboutTopicMismatch`), `src/occupancy_grid_node_main.cpp`.*
