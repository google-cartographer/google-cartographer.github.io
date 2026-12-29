---
title: Command-line tools
parent: ROS API reference
nav_order: 4
---

# Command-line tools
{: .no_toc }

Run each with `ros2 run cartographer_ros <name>`. [Command-line flags](ros-api.md#command-line-flags) explains the flag syntax.

1. TOC
{:toc}

## cartographer_pbstream_to_ros_map

Converts a `.pbstream` into a `.pgm` image and a `.yaml` file for a map server. It doesn't need a running node.

```bash
ros2 run cartographer_ros cartographer_pbstream_to_ros_map \
  -pbstream_filename ~/maps/office.pbstream -map_filestem ~/maps/office -resolution 0.05
```

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-pbstream_filename` | string | **required** | Input file |
| `-map_filestem` | string | `map` | Output path without extension |
| `-resolution` | double | `0.05` | Cell size in meters |

The path you give is written into the YAML file as it is. If it is relative and contains a directory, as in `maps/office`, the map server later looks for `maps/maps/office.pgm` and fails. Use an absolute path, or run the command inside the target directory.

*Source: `src/pbstream_to_ros_map_main.cpp`, `src/ros_map.cpp`.*

## cartographer_pbstream_map_publisher

A node that loads a `.pbstream` and publishes it once as an occupancy grid. The ROS node name is `cartographer_pbstream_map_publisher`.

```bash
ros2 run cartographer_ros cartographer_pbstream_map_publisher -pbstream_filename ~/maps/office.pbstream
```

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-pbstream_filename` | string | **required** | Input file |
| `-map_topic` | string | `map` | Topic to publish on |
| `-map_frame_id` | string | `map` | Frame of the published map |
| `-resolution` | double | `0.05` | Cell size in meters |

| Publishes | Type | QoS |
|:--|:--|:--|
| `map`, or the value of `-map_topic` | `nav_msgs/msg/OccupancyGrid` | Reliable, transient local, depth 1 |

It has no subscriptions, services, parameters of its own or TF.

*Source: `src/pbstream_map_publisher_main.cpp`.*

## cartographer_rosbag_validate

Checks a ROS 2 bag for common mistakes. Run it on every new robot before tuning.

```bash
ros2 run cartographer_ros cartographer_rosbag_validate -bag_filename ~/bags/test_run
```

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-bag_filename` | string | **required** | Bag to check |
| `-dump_timing` | bool | `false` | Write `timing_<frame_id>.csv` files to the current directory, with message index, recording time and sensor time |

It looks at point clouds, both laser types, IMU, odometry and TF, and always prints a histogram of the time between messages. It warns about:

| Message | Meaning |
|:--|:--|
| `IMU linear acceleration is …` | A reading outside 3–30 m/s². Wrong unit, or gravity has been removed. |
| `Average IMU linear acceleration is …` | Outside 9.5–10.5 m/s² on average |
| `… has a large gap, largest is …` | More than 0.1 s between range messages, or 0.05 s between IMU messages |
| `… measurements overlap in time` | A scan starts before the previous one ended. Check time stamps and `time_increment`. |
| `… is not sequential in time` or `… jumps backwards in time` | Messages are out of order |
| `… sends exactly the same range measurements multiple times` | The driver repeats old data |
| `… differing by … s` | More than 0.1 s between the sensor's time and the time of recording. Clocks are not synchronized, or there is a delay. |
| `… is send on multiple topics` | Two topics share a `frame_id`. Results are mixed up, since it analyzes by frame. |
| `Input contains transform message from frame_id "map"` | The bag was recorded while SLAM or localization was running |
| `Odometry pose is invalid` | Contains NaN, or a quaternion that is not normalized |

A bag that contains an *empty* point cloud or scan crashes the tool, because it reads the first point without checking. A laser scan counts as empty if all its readings are `inf`.

*Source: `src/rosbag_validate_main.cpp`.*

## cartographer_assets_writer

Creates point clouds, images and maps from a bag and a `.pbstream`. [Assets writer](assets-writer.md) explains how to use it.

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-configuration_directory` | string | **required** | First directory to search for Lua files |
| `-configuration_basename` | string | **required** | Lua file with the pipeline |
| `-bag_filenames` | string | **required** | Comma-separated list of bags, in the order of the trajectories |
| `-pose_graph_filename` | string | **required** | The `.pbstream` file |
| `-urdf_filename` | string | `""` | URDF file with the fixed sensor transforms |
| `-use_bag_transforms` | bool | `true` | Use `/tf` and `/tf_static` from the bags |
| `-output_file_prefix` | string | `""` | Put in front of every output file name. By default, the first bag's name plus `_`. |

*Source: `src/assets_writer_main.cpp`, `src/assets_writer.cpp`.*
