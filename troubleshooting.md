---
title: Troubleshooting
nav_order: 11
---

# Troubleshooting
{: .no_toc }

When a Cartographer node aborts, look for the **first line that starts with `F`**, such as `F20260110 … sensor_bridge.cpp:33] Check failed: …`. Everything after it is a stack trace. The same line is in `/tmp/cartographer_node.FATAL`.

If there is no message, start with [No map and no error](#no-map-and-no-error). If there is a map but it looks wrong, see [Tuning](tuning.md).

1. TOC
{:toc}

## No map and no error

Cartographer waits until **every** configured sensor has delivered data, and it doesn't tell you which one is missing at once. After a while it logs a line like this, with the trajectory and topic it is waiting for:

```text
Queue waiting for data: (0, imu)
```

Work through this list:

1. **Names.** `ros2 node info /cartographer_node` lists the subscriptions. Compare them with `ros2 topic list`, and [remap](your-robot.md#remapping) those that differ.
2. **Data.** `ros2 topic hz <topic>` for each of them, the IMU included. Turn off sensors you don't have: `use_odometry`, `use_nav_sat`, `use_landmarks` and `TRAJECTORY_BUILDER_2D.use_imu_data`.
3. **TF.** `ros2 run tf2_ros tf2_echo <tracking_frame> <sensor frame>` must work for every sensor. See [TF and time](#tf-and-time).
4. **Time.** With a bag or a simulator, is `use_sim_time` true on all nodes, and does the bag play with `--clock`?
5. **Sampling ratios.** None may be `0.`.
6. **Accumulation.** With `num_accumulated_range_data = 160`, copied from the 3D backpack, a 10 Hz lidar needs 16 seconds for one scan.
7. **Landmarks and GPS.** With `collate_landmarks` or `collate_fixed_frame` set to true, SLAM waits for each new message.

If `/submap_list` has data but `/map` doesn't, the occupancy grid node isn't running, or your subscriber doesn't match its [QoS](occupancy-grid-node.md#topics).

*Source: core library `sensor/internal/ordered_multi_queue.cc`; `cartographer_ros/src/node.cpp`.*

## The node doesn't start

| Message | Cause and fix |
|:--|:--|
| `flag '…' was defined more than once` | Known bug in a source build. Apply the [fix](installation.md#fix-the-duplicate-flag-error). |
| `found unknown ROS arguments: '-configuration_directory', …` | Flags must come *before* `--ros-args`. |
| `-configuration_directory is missing.` | The flag is absent, empty or misspelled. |
| `File '….lua' was not found.` | Wrong `-configuration_basename` or directory, or a misspelled `include`. |
| `Key '…' not in dictionary` | A required option is missing. Compare with the [complete example](robot-2d.md#configuration). |
| `Key '…' was used the wrong number of times.` | A misspelled or obsolete key. Remove it. |
| `attempt to index a nil value (global '…')` | A misspelled table name, or a missing `include` |
| `Check failed: options.use_trajectory_builder_2d() != options.use_trajectory_builder_3d()` | Set exactly one of the two to `true`. |
| `Configuration error: 'num_laser_scans', …` | All range sensor counts are zero. |
| `Failed to open proto stream '…'` | The `.pbstream` doesn't exist. After `=` or a comma, the shell doesn't expand `~`, so use `$HOME`. |
| `The file containing the state to be loaded must be a .pbstream file.` | Rename the file. |
| `basic_filebuf::underflow error reading the file: Is a directory` | Seen with the RoboStack packages for Humble, whose built-in path to the core Lua files is wrong. Copy the core library's `configuration_files/*.lua` into your own configuration directory. |
| `Cannot trim with less than 2 submaps` | `max_submaps_to_keep` must be at least 2. |

If a **flag has no effect**, check its spelling, since unknown flags are ignored without a message. See [Command-line flags](ros-api.md#command-line-flags).

## The node aborts while running

| Message | Cause and fix |
|:--|:--|
| `The frame_id … should not start with a /.` | See [below](#frame-names-with-a-leading-slash). |
| `The IMU frame must be colocated with the tracking frame.` | Set `tracking_frame` to the IMU's frame, or to one at the same position. The rotation may differ. |
| `Your IMU data claims to not contain …` | The first covariance element is `-1`, which means "not measured". Cartographer needs both angular velocity and linear acceleration. If the values are in fact valid, fix the driver. An IMU that only sends an orientation can't be used. |
| `pose_extrapolator.cc:…] Check failed: timed_pose_queue_.empty() …` | Odometry's time jumped back. Typical with `ros2 bag play --loop`, a restarted simulation, or two odometry publishers. Restart the node for each playback. |
| `Encountered a point with a larger stamp than the last point in the cloud.` | The points aren't sorted by time. The last one must have the largest `time`. |
| `Passed point cloud has inconsistent number of intensities and ranges.` | `TRAJECTORY_BUILDER_3D.use_intensities` doesn't work with `cartographer_ros`, which never fills in the intensities. Set it to `false`. |
| `Check failed: msg.angle_max > msg.angle_min`, or similar in `msg_conversion.cpp` | The `LaserScan` header fields contradict each other. Fix the driver. |
| Aborts after a `start_trajectory` call | The Lua file is missing or invalid. See the [warning](messages.md#starttrajectory). |

## TF and time

| Symptom | Cause and fix |
|:--|:--|
| `"…" passed to lookupTransform argument target_frame does not exist.` | Nothing publishes `tracking_frame`. Run `robot_state_publisher`, and check the name. |
| `Lookup would require extrapolation into the past`, or the `map → odom` transform has values in the **millions** | The bag's time and the computer's clock are mixed. Set `use_sim_time` to `true` on `cartographer_node`, and play with `--clock`. The huge numbers come from predicting years ahead. |
| `Lookup would require extrapolation into the future` | The transform arrives after the scan. Raise `lookup_transform_timeout_sec`, or publish the transform more often. |
| `Could not find a connection between 'map' and 'base_link'` | `published_frame` isn't part of the robot's TF tree. |
| The robot flickers between two places | Two nodes publish the same transform. Either set `provide_odom_frame = false`, or stop the other `odom` publisher. Don't run AMCL at the same time. |
| No map from a bag played with `--start-offset` | `/tf_static` was skipped. Play from the beginning, or run `robot_state_publisher`. |
| `map` disappears from TF when the bag ends | Expected. Without `/clock`, [nothing new is sent](cartographer-node.md#provided-transforms). |
| `Ignored subdivision of a LaserScan message … because previous subdivision time … is not before current subdivision time` | Scans overlap in time, or repeat a time stamp. Check for two publishers on one topic. If `time_increment` is 0, set `num_subdivisions_per_laser_scan = 1`, since all pieces then have the same time. |
| `Dropped … earlier points.` | A range message contains points older than data already processed. Usually harmless at the start. If you see it often, the sensors' clocks disagree. |

### Frame names with a leading slash

Old ROS 1 recordings use names like `/base_link`. tf2 doesn't allow the slash, so Cartographer aborts. This script copies a ROS 2 bag and removes it. Convert the bag [to ROS 2](demo-bags.md#convert-a-ros-1-bag) first.

```python
#!/usr/bin/env python3
"""Copy a ROS 2 bag and remove leading slashes from its frame names."""
import sys

import rosbag2_py
from rclpy.serialization import deserialize_message, serialize_message
from rosidl_runtime_py.utilities import get_message

source, destination = sys.argv[1:3]
converter = rosbag2_py.ConverterOptions('cdr', 'cdr')
storage = rosbag2_py.Info().read_metadata(source, '').storage_identifier

reader = rosbag2_py.SequentialReader()
reader.open(rosbag2_py.StorageOptions(uri=source, storage_id=storage), converter)
writer = rosbag2_py.SequentialWriter()
writer.open(rosbag2_py.StorageOptions(uri=destination, storage_id=storage), converter)

types = {}
for topic in reader.get_all_topics_and_types():
    writer.create_topic(topic)
    types[topic.name] = get_message(topic.type)

while reader.has_next():
    topic, data, stamp = reader.read_next()
    message = deserialize_message(data, types[topic])
    for part in [message, *getattr(message, 'transforms', [])]:
        if hasattr(part, 'header'):
            part.header.frame_id = part.header.frame_id.lstrip('/')
        if hasattr(part, 'child_frame_id'):
            part.child_frame_id = part.child_frame_id.lstrip('/')
    writer.write(topic, serialize_message(message), stamp)
```

```bash
python3 fix_frames.py old_bag fixed_bag     # fixed_bag must not exist yet
```

Every message type in the bag must be installed. *(Tested with a 2D bag on Jazzy, and on Humble.)*

## Bags

| Message | Cause and fix |
|:--|:--|
| `No storage could be initialized for the input URI` | The path is wrong, or it is a ROS 1 `.bag`, which must be [converted](demo-bags.md#convert-a-ros-1-bag). |
| `Exception on parsing info file: yaml-cpp: error … bad conversion` | The bag is in a newer format than this distro reads. For Humble, convert with `--dst-version 8`. |
| `Expected resolved topic "…" not found in bag file(s).` | Offline node. The names don't match. Remapping works the [other way round](offline-node.md#remapping) here. |
| `Check failed: playable_bags_.back().IsMessageAvailable()` | The bag is empty or shorter than about one second. |
| `trajectory_id 0 has finished but modification is requested, skipping.` | The bags [overlap in time](offline-node.md#several-bags). |
| `cartographer_rosbag_validate` crashes | The bag contains an [empty scan](cli-tools.md#cartographer_rosbag_validate). |

## Maps

| Symptom | Cause and fix |
|:--|:--|
| Map server can't find the `.pgm` | The map was written with a [relative path](cli-tools.md#cartographer_pbstream_to_ros_map). |
| `write_state` returns code 3 | The directory doesn't exist or isn't writable, or the path contains `~`. |
| The latest area is missing from a saved map | Save with `include_unfinished_submaps: true`. |
| The map wasn't saved on Ctrl-C | `ros2 launch` [killed the node](cartographer-node.md#shutdown) before it was done. |
| A loaded map stays invisible | It may be a 2D state in a 3D node, or the reverse. There is no error message for this. |
| Changing `resolution` has no effect | The parameter is ignored. [Use the flag](occupancy-grid-node.md#the-resolution-parameter-does-nothing). |
| `/map` is empty after loading | Check that you didn't set `-include_frozen_submaps=false`. |

## RViz

| Symptom | Cause and fix |
|:--|:--|
| Three plugins failed to load, no window, or no robot model | Known faults of the [shipped configurations](rviz.md#the-shipped-configurations) |
| Nothing is shown, though `/submap_list` has data | *Fixed Frame* isn't `map`, or RViz doesn't have `use_sim_time`. In a namespace, set the [query service](rviz.md#in-a-namespace). |
| Map jumps while driving | Normal when a loop closes. Constant jumping points to [false loop closures](tuning.md#global-slam). |

*Sources: `cartographer_ros/src/` (`sensor_bridge.cpp`, `msg_conversion.cpp`, `tf_bridge.cpp`, `node.cpp`, `node_main.cpp`, `playable_bag.cpp`, `offline_node.cpp`, `map_builder_bridge.cpp`) and, in the core library, `common/lua_parameter_dictionary.cc`, `mapping/pose_extrapolator.cc`, `mapping/internal/range_data_collator.cc`. Most messages were provoked on Jazzy. Not provoked: unsorted points, contradicting scan fields, "extrapolation into the future", "could not find a connection", and `Dropped … earlier points`.*
