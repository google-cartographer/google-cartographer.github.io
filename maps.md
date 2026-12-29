---
title: Maps and localization
nav_order: 7
has_children: true
has_toc: false
---

# Maps and localization
{: .no_toc }

Cartographer saves its state in a `.pbstream` file: all submaps, nodes, constraints and the options used. You can load it again to localize or to continue mapping, and convert it into other formats.

| You want to… | Go to |
|:--|:--|
| Save the map you just made | [Finish and save](#save-the-state) |
| Use it with Nav2 or another map server | [Convert to a ROS map](#convert-to-a-ros-map) |
| Find the robot in a saved map | [Pure localization](localization.md) |
| Add a new area to a saved map | [Extend a map](#extend-a-map) |
| Build the best map from a recording | [Offline processing](#offline-processing) |
| Export a point cloud or X-ray image | [Assets writer](assets-writer.md) |

1. TOC
{:toc}

## Finish and save
{: #save-the-state }

```bash
# 1. Stop taking in data, and run a last optimization
ros2 service call /finish_trajectory cartographer_ros_msgs/srv/FinishTrajectory "{trajectory_id: 0}"

# 2. Write the file
ros2 service call /write_state cartographer_ros_msgs/srv/WriteState \
  "{filename: '$HOME/maps/office.pbstream', include_unfinished_submaps: true}"
```

- **You can save without finishing.** `write_state` also works while mapping, for example as a regular backup. The trajectory continues.
- **Finishing is final.** A finished trajectory can't be resumed, but you can start a new one with [`start_trajectory`](messages.md#starttrajectory).
- **Not sure about the ID?** The first trajectory is 0. `get_trajectory_states` lists them all.
- **Check the response.** Only `code=0` means the file was written. Any other code usually means that the directory doesn't exist or isn't writable. The path must be complete, because `~` is not expanded.

To save automatically on shutdown, start the node with `-save_state_filename <path>`. It then finishes, optimizes and saves when you press Ctrl-C. Under `ros2 launch`, a large map can [run out of time](cartographer-node.md#shutdown).

*Source: `src/node.cpp`, `src/node_main.cpp`, `src/map_builder_bridge.cpp`.*

## Convert to a ROS map

```bash
ros2 run cartographer_ros cartographer_pbstream_to_ros_map \
  -pbstream_filename $HOME/maps/office.pbstream -map_filestem $HOME/maps/office
ros2 run nav2_map_server map_server --ros-args -p yaml_filename:=$HOME/maps/office.yaml
```

The first command writes `office.pgm` and `office.yaml`. Use absolute paths, for the reason given in [Command-line tools](cli-tools.md#cartographer_pbstream_to_ros_map). The map server is a lifecycle node, which Nav2 normally activates for you.

There are other ways to get an occupancy grid:

| Method | When |
|:--|:--|
| `ros2 run nav2_map_server map_saver_cli -f office` | Saves what is on `/map` at that moment. No `.pbstream` needed. |
| [`cartographer_pbstream_map_publisher`](cli-tools.md#cartographer_pbstream_map_publisher) | Publishes a `.pbstream` on `/map` without writing files |
| [Assets writer](assets-writer.md) with `write_ros_map` | For 3D, or to filter the points first. It draws the map again from the sensor data. |

{: .note }
> For 3D, the first three methods project everything onto the floor plane, including floor and ceiling. Use the assets writer with a height filter.

## Inspect a .pbstream
{: #inspect-a-pbstream }

This lists the trajectories, with the number of nodes and submaps in each, and the options they were made with:

```bash
cartographer_pbstream info $HOME/maps/office.pbstream
```

Add `-all_debug_strings` to print the entire contents.

To look at a file in RViz, with trajectories and constraints:

```bash
ros2 launch cartographer_ros visualize_pbstream.launch.py pbstream_filename:=$HOME/maps/office.pbstream
```

Files made with ROS 1 can be loaded, since the format is the same. Very old ones have format version 1, and 3D mode refuses those with a message about `rotational histograms`. Convert them first *(from the code; not tested)*:

```bash
cartographer_pbstream migrate old.pbstream new.pbstream    # -include_unfinished_submaps=false drops those submaps
```

*Source: core library `io/internal/pbstream_info.cc`, `io/internal/pbstream_migrate.cc` and `mapping/map_builder.cc`.*

## Extend a map

Load the state **unfrozen** and drive again, starting in an area that is already mapped:

```bash
ros2 run cartographer_ros cartographer_node \
  -configuration_directory ~/config -configuration_basename my_robot_2d.lua \
  -load_state_filename ~/maps/office.pbstream -load_frozen_state=false
```

The old map is trajectory 0 and the new run is trajectory 1. The new run first appears at the origin of the map. It snaps into place once loop closures connect the two, which can take a while. To avoid that, give an [initial pose](localization.md#give-an-initial-pose).

Unfrozen means that the optimizer may also move the old submaps, so both runs fit together. Keep the default, frozen, if the old map must not change. In either case, saving writes both trajectories into one file.

A few details:

- `get_trajectory_states` reports a trajectory loaded unfrozen as `ACTIVE`, although it receives no data.
- Use the same kind of map. A 2D state loaded by a 3D node gives **no error**, and no useful result.
- The file name must end in `.pbstream`.

## Several trajectories

One node can hold many trajectories, but only **one active trajectory can use a given topic**, and a service request can't choose topic names. In practice this means one run after another: finish a trajectory, then start the next. Runs from several robots, or several bags, are best combined with the [offline node](offline-node.md#several-bags).

## Offline processing

The [offline node](offline-node.md) builds a map from a bag as fast as it can. Prefer it for the final map. It never drops data, so you can use slower and more accurate settings than the robot could handle live. It saves the `.pbstream` by itself.

A good routine is to record a bag on the robot, tune with the offline node, make the final map offline, and use live SLAM only for localization.

*Tested on Jazzy with simulated 2D data: saving, converting, `map_server` and `map_saver_cli`, extending, and `visualize_pbstream`.*
