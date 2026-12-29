---
title: cartographer_offline_node
parent: ROS API reference
nav_order: 3
---

# cartographer_offline_node
{: .no_toc }

Runs SLAM on one or more bags as fast as the computer allows, saves the result and exits. It gives the best maps, because no data is ever dropped. The ROS node name is `cartographer_offline_node`.

1. TOC
{:toc}

## Example

```bash
ros2 run cartographer_ros cartographer_offline_node \
  -configuration_directory ~/config \
  -configuration_basenames my_robot_2d.lua \
  -bag_filenames ~/bags/run1 \
  -save_state_filename ~/maps/run1.pbstream
```

## Command-line flags

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-configuration_directory` | string | **required** | First directory to search for Lua files. |
| `-configuration_basenames` | string | **required** | One Lua file for all bags, or a comma-separated list with one for each. See [Several bags](#several-bags). |
| `-bag_filenames` | string | `""` | Comma-separated list of ROS 2 bags. Required unless `-load_state_filename` is given. |
| `-urdf_filenames` | string | `""` | Comma-separated list of URDF files. Their *fixed* joints are used as transforms. Xacro files must be converted first. |
| `-use_bag_transforms` | bool | `true` | Use `/tf` and `/tf_static` from the bags. |
| `-load_state_filename` | string | `""` | Load this `.pbstream` first. |
| `-load_frozen_state` | bool | `true` | Load it as a frozen map. |
| `-save_state_filename` | string | `""` | Output file. By default, `<first bag>.pbstream` next to the first bag. |
| `-keep_running` | bool | `false` | Don't exit when finished, so that you can look at the result in RViz. |
| `-skip_seconds` | double | `0` | Skip this much at the beginning. Fractions are cut off: `1.9` skips 1 second. |
| `-collect_metrics` | bool | `false` | As for [`cartographer_node`](cartographer-node.md#metrics). |

Remember to write boolean flags [with `=`](ros-api.md#command-line-flags).

*Source: `src/offline_node.cpp`.*

## ROS parameters

| Parameter | Type | Effect |
|:--|:--|:--|
| `bagfile_progress_pub_interval` | double | Meant to set the period of `bagfile_progress`, but has **no effect** |

{: .bug }
> `src/playable_bag.cpp` stores the *return value* of `get_parameter_or()`, a boolean, in the interval. So the interval is always 1 second, and the declared default is an uninitialized number. (Read from the code. In a test, the parameter could be set, and its default read 0.0.)

## Remapping

{: .warning }
> Remapping works the **other way round** from `cartographer_node`. The offline node doesn't subscribe to anything. It takes each topic name *in the bag*, applies your remapping rules, and compares the result with the names it expects.

```bash
# The bag contains /front_laser/scan and /imu/data
ros2 run cartographer_ros cartographer_offline_node … \
  --ros-args -r /front_laser/scan:=scan -r /imu/data:=imu
```

In a launch file, `SetRemap('/front_laser/scan', 'scan')` or `remappings=[('/front_laser/scan', 'scan')]` does the same. If a topic isn't found, the node logs `Expected resolved topic "/scan" not found in bag file(s)` and lists the topics that are available.

## Several bags

Each bag becomes one trajectory, and all of them are combined into one map if they overlap in space.

- **Give a single configuration file.** With several, the node expects each bag's topics to have the prefix `bag_1_`, `bag_2_` and so on. Remapping rules apply to all bags alike, so bags with the same topic names can't satisfy this.
- **If the bags overlap in time**, for example from two robots, also set this in the Lua file:

  ```lua
  MAP_BUILDER.collate_by_trajectory = true
  ```

  Otherwise the node aborts when the first bag ends, with `trajectory_id 0 has finished but modification is requested, skipping.`

To add a new bag to an existing map, load the map unfrozen:

```bash
ros2 run cartographer_ros cartographer_offline_node … \
  -load_state_filename ~/maps/run1.pbstream -load_frozen_state=false \
  -bag_filenames ~/bags/run2 -save_state_filename ~/maps/both.pbstream
```

## Topics, services and TF

The node publishes the same topics and offers the same services as [`cartographer_node`](cartographer-node.md#published-topics), and also publishes:

| Topic | Type | QoS | Contents |
|:--|:--|:--|:--|
| `clock` | `rosgraph_msgs/msg/Clock` | Reliable, volatile, depth 1 | Time from the bag, after each message. Set `use_sim_time` on RViz and other nodes. |
| `/tf` | `tf2_msgs/msg/TFMessage` | Reliable, volatile | Transforms from the bag, **including** its `/tf_static`, plus Cartographer's own |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | Reliable, transient local | Fixed transforms from the URDF files |
| `bagfile_progress` | [`cartographer_ros_msgs/msg/BagfileProgress`](messages.md#bagfileprogress) | Reliable, volatile, depth 10 | Progress, only with a subscriber |

It has no sensor subscriptions. The required TF transforms are the same as for `cartographer_node`, but they must come from the bag or from `-urdf_filenames`. A running `robot_state_publisher` is not used.

{: .bug }
> With `-keep_running`, the node publishes `/clock` without pause, about 12,000 times per second in our test, because a period of 1/30 s is rounded down to 0 ms. It wastes CPU time but does no other harm.

## Limits

- The last second of each bag is not processed. The node reads one second ahead so that transforms are always available. A bag shorter than that aborts it.
- The bag's `/tf` must not contain an earlier `map → odom` transform from Cartographer or another localizer, or the two will conflict.

*Source: `src/offline_node.cpp`, `src/playable_bag.cpp`, `src/node.cpp` (`ComputeDefaultSensorIdsForMultipleBags`), `src/urdf_reader.cpp`.*
