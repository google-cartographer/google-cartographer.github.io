---
title: Quick start
nav_order: 3
---

# Quick start

This takes you from an [installed package](installation.md) to a visible map, using a public 2D recording (94 MB, 6 minutes). If your robot already publishes a laser scan, you can go straight to [Your own robot](your-robot.md).

## 1. Download and convert a recording

The public recordings are ROS 1 bags, so convert one first. `rosbags` is a Python tool that needs no ROS 1 installation.

```bash
sudo apt install pipx
pipx install rosbags && pipx ensurepath     # then open a new terminal

mkdir -p ~/bags && cd ~/bags
wget https://storage.googleapis.com/cartographer-public-data/bags/backpack_2d/b2-2016-04-05-14-44-52.bag
```

Convert it on Jazzy, Lyrical or Rolling:

```bash
rosbags-convert --src b2-2016-04-05-14-44-52.bag --dst museum
```

On **Humble**, write the older bag format:

```bash
rosbags-convert --src b2-2016-04-05-14-44-52.bag --dst museum --dst-version 8
```

[Demo recordings](demo-bags.md) explains the conversion and lists more bags.

## 2. Build a map

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
ros2 launch cartographer_ros demo_backpack_2d.launch.py bag_filename:=$HOME/bags/museum
```

This plays the bag, runs SLAM and opens RViz. Submaps appear within a few seconds, and the map grows as the recording plays.

RViz first reports that three plugins failed to load (`teleop_panel/Teleop`, `wyca_rviz_plugin/Wyca` and `nav2_rviz_plugins/GoalTool`). The shipped RViz configuration refers to them by mistake. Close the messages; [nothing is missing](rviz.md#the-shipped-configurations).

## 3. Save the map

While the launch file is still running, open a second terminal:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash

ros2 service call /finish_trajectory cartographer_ros_msgs/srv/FinishTrajectory "{trajectory_id: 0}"
ros2 service call /write_state cartographer_ros_msgs/srv/WriteState \
  "{filename: '$HOME/bags/museum_map.pbstream', include_unfinished_submaps: true}"

ros2 run cartographer_ros cartographer_pbstream_to_ros_map \
  -pbstream_filename $HOME/bags/museum_map.pbstream -map_filestem $HOME/bags/museum_map
```

You now have `museum_map.pgm` and `museum_map.yaml`, ready for Nav2's map server, and `museum_map.pbstream`, which Cartographer can load again.

## Faster: skip the playback

The [offline node](offline-node.md) reads the bag directly, usually many times faster than real time:

```bash
ros2 launch cartographer_ros offline_backpack_2d.launch.py bag_filenames:=$HOME/bags/museum
```

When it finishes, it writes `~/bags/museum.pbstream`. RViz stays open until you close it.

## Next steps

- [Run it on your own robot](your-robot.md)
- [Localize in the map you made](localization.md)

{: .note }
> **What was tested:** the conversion, these launch files and the saving steps were tested with a simulated ROS 1 bag that has the same topics, message types and frames. The download itself was not possible in the test environment.
