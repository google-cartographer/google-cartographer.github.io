---
title: Home
nav_order: 1
---

# Cartographer for ROS 2
{: .no_toc }

Cartographer builds maps in 2D or 3D from laser scanners or lidars, and works out where the robot is while it does so (SLAM). It can also localize a robot in a map it built earlier. `cartographer_ros` connects it to ROS.

{: .warning }
> **ROS 2 only.** This site documents the `ros2` branch of [ros2/cartographer_ros](https://github.com/ros2/cartographer_ros). The [official documentation](https://google-cartographer-ros.readthedocs.io/) on Read the Docs describes ROS 1, and many of its commands don't work here. If you come from ROS 1, see [Not ported from ROS 1](not-ported.md).

## Where to start

| You want to… | Read |
|:--|:--|
| Install it | [Installation](installation.md) |
| See a map quickly | [Quick start](quick-start.md) |
| Run it on your robot | [Your own robot](your-robot.md) |
| Look up a topic, service, flag or parameter | [ROS API reference](ros-api.md) |
| Look up a Lua option | [Configuration](configuration.md) |
| Save a map, or localize in one | [Maps and localization](maps.md) |
| Improve a bad map | [Tuning](tuning.md), after [How it works](how-it-works.md) |
| Fix an error | [Troubleshooting](troubleshooting.md) |

## How it fits together

There are three ROS packages, plus the core library, which knows nothing about ROS:

| Package | Contents |
|:--|:--|
| `cartographer` | The SLAM algorithm and its default Lua options ([ros2/cartographer](https://github.com/ros2/cartographer)) |
| `cartographer_ros` | The nodes and tools, launch files and example configurations |
| `cartographer_ros_msgs` | Message and service definitions |
| `cartographer_rviz` | RViz plugin that shows submaps |

On a robot you normally run two nodes:

```text
 scan / points2 ─┐
 imu ────────────┤                      submap_list        cartographer_
 odom ───────────┼─► cartographer_node ─────────────────► occupancy_grid_node ─► map
 fix, landmark ──┤         │     ▲                            │
 /tf (sensors) ──┘         │     └──────── submap_query ──────┘
                           ▼
                 /tf: map → odom → base_link
```

- **`cartographer_node`** does the SLAM. It publishes the robot's pose as a TF transform, and the map as many small *submaps*.
- **`cartographer_occupancy_grid_node`** joins the submaps into one `nav_msgs/OccupancyGrid`, the format Nav2 and RViz expect.

The other executables work on files. [`cartographer_offline_node`](offline-node.md) processes bags as fast as possible, and four [command-line tools](cli-tools.md) check bags and convert maps.

Settings live in two places. A **Lua file** holds the SLAM configuration, and **command-line flags** tell each node which file to use. ROS parameters are hardly used.

## Supported ROS 2 distros

Humble, Jazzy, Lyrical and Rolling have released packages. See [Distro support](installation.md#distro-support).

## What this site documents

| Repository | Branch | Commit |
|:--|:--|:--|
| [ros2/cartographer_ros](https://github.com/ros2/cartographer_ros) | `ros2` | [`743345256b43a7fd95765d40c7332b6f31ab66bb`](https://github.com/ros2/cartographer_ros/tree/743345256b43a7fd95765d40c7332b6f31ab66bb) (2025-05-23), the head of the branch on 2026-12-28 |
| [ros2/cartographer](https://github.com/ros2/cartographer) | `ros2` | [`1489fc933b6e0b1da936ca08af462abe559dd02e`](https://github.com/ros2/cartographer/tree/1489fc933b6e0b1da936ca08af462abe559dd02e) (2025-05-20) |

Reference pages name the source files behind them. Unless a page says otherwise, paths starting with `src/`, `include/`, `launch/` or `configuration_files/` are inside the `cartographer_ros` package.

{: .bug }
> At this commit, a plain source build produces a `cartographer_node` that exits immediately. The released binary packages come from an earlier commit. If you build from source, apply the [three-line fix](installation.md#fix-the-duplicate-flag-error).

### How it was tested

Both repositories were built at these commits on Jazzy, from conda packages (RoboStack) on Ubuntu 24.04, with small changes for that newer toolchain and the fix above. The commands on this site were run there with **simulated** 2D and 3D sensor data. The Humble release 2.0.9002 was run with a converted 2D bag. A script compared every flag, topic, service, message field and Lua option, with its default, against the source. Pages say so where something was only read in the code.

## License and credits

Cartographer and `cartographer_ros` are copyright The Cartographer Authors, and the ROS 2 conversion is also copyright Wyca Robotics. They are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). This documentation is unofficial, is not endorsed by the Cartographer project, and is under the same license. Parts of it are adapted from the original documentation. A copy of the license is in this site's repository.
