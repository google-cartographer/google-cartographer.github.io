---
title: cartographer_occupancy_grid_node
parent: ROS API reference
nav_order: 2
---

# cartographer_occupancy_grid_node
{: .no_toc }

Joins Cartographer's submaps into a single `nav_msgs/OccupancyGrid`. The ROS node name is `cartographer_occupancy_grid_node`.

1. TOC
{:toc}

## Command-line flags

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-resolution` | double | `0.05` | Cell size of the published grid, in meters. |
| `-publish_period_sec` | double | `1.0` | Period between maps. Also the time limit for fetching one submap. |
| `-include_frozen_submaps` | bool | `true` | Include submaps of a loaded, frozen map. |
| `-include_unfrozen_submaps` | bool | `true` | Include submaps that are being built. The two must not both be false. |
| `-occupancy_grid_topic` | string | `map` | **No effect**, see below. |

{: .bug }
> `-occupancy_grid_topic` is defined but never used. The node always publishes on `map`. To change the name, remap it: `--ros-args -r map:=other_map`.

## The `resolution` parameter does nothing

Most launch files, including the shipped ones, contain:

```python
parameters=[{'use_sim_time': True}, {'resolution': 0.05}]    # resolution is ignored
```

The node never declares a `resolution` parameter, so ROS ignores the value and the flag's default is used. Nobody notices, because both are 0.05. `ros2 param get /cartographer_occupancy_grid_node resolution` answers `Parameter not set`.

To change the resolution, pass the flag:

```python
arguments=['-resolution', '0.1']
```

The only useful parameter is `use_sim_time`, and it makes little difference here: the map carries the time stamp of the last `submap_list`, and the publishing timer runs on wall time.

## Topics

| Direction | Topic | Type | QoS |
|:--|:--|:--|:--|
| Subscribes | `submap_list` | [`cartographer_ros_msgs/msg/SubmapList`](messages.md#submaplist) | Reliable, volatile, depth 10 |
| Publishes | `map` | `nav_msgs/msg/OccupancyGrid` | Reliable, **transient local**, depth 10 |

Because `map` is transient local, late subscribers receive the last map, provided they also ask for transient local. Nav2 does. On the command line, add `--qos-durability transient_local`.

Cell values are `-1` for unknown, and otherwise `0` (free) to `100` (occupied). Intermediate values are normal.

## Service client

The node calls `submap_query` ([`SubmapQuery`](messages.md#submapquery)) on `cartographer_node` for each new or changed submap. If you put the two nodes in different namespaces, remap both `submap_list` and `submap_query`.

It uses no TF. The map is published in `map_frame`.

*Source: `src/occupancy_grid_node_main.cpp`, `src/submap.cpp`, `src/msg_conversion.cpp` (`CreateOccupancyGridMsg`).*
