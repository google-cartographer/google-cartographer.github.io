---
title: RViz plugin
nav_order: 10
---

# RViz plugin
{: .no_toc }

The package `cartographer_rviz` adds one display to RViz 2, the **SubmapsDisplay**. It draws every submap at its latest pose, so you see corrections immediately. `/map` is only redrawn once per second and can't show single submaps.

1. TOC
{:toc}

## Set up a view

1. Set *Fixed Frame* to `map`.
2. Choose *Add → By display type → cartographer_rviz → SubmapsDisplay*.
3. Set its *Topic* to `/submap_list`.
4. Set *Tracking frame* to a frame of your robot, if you have no `base_link`.
5. Add the standard displays you need:

| Display | Topic | Shows |
|:--|:--|:--|
| PointCloud2 | `/scan_matched_points2` | The latest scan where SLAM placed it. It should lie exactly on the walls. |
| MarkerArray | `/trajectory_node_list` | Path of each trajectory |
| MarkerArray | `/constraint_list` | [Constraints](#read-the-constraints) |
| MarkerArray | `/landmark_poses_list` | Landmarks |
| Map | `/map` | Occupancy grid. Set *Durability Policy* to *Transient Local*. |

If the display type is missing, install `ros-$ROS_DISTRO-cartographer-rviz`, source the setup file again and restart RViz.

## Properties

| Property | Default | Effect |
|:--|:--|:--|
| Topic | | A `cartographer_ros_msgs/msg/SubmapList` topic |
| Submap query service | `/submap_query` | Service that delivers the submap images. Change it if the node runs in a namespace. |
| Tracking frame | `base_link` | Submaps far above or below this frame fade out. Useful in buildings with several floors. |
| Fade-out distance | `1` | Height difference in meters at which fading starts. At three times this value, a submap is invisible. |
| High Resolution | on | Draw the fine grid |
| Low Resolution | off | Draw the coarse grid. 3D only. |
| Submaps → All | on | Show or hide all submaps |
| Submaps → All Submap Pose Markers | on | Show each submap's axes and its label `(trajectory,submap)` |
| Submaps → Trajectory *n* | | One entry per trajectory, with a switch for each submap. The names have the form `index.version`. The version is the number of scans inserted so far, and stops changing when the submap is finished. |

To check one submap at a time, switch off *All*, open *Trajectory 0* and tick single entries.

## Read the constraints

![A map in RViz with yellow loop closure lines and very short cyan lines](assets/images/rviz-loop-closures.png)

*Loop closures in a simulated building, with intra-submap constraints hidden. The yellow lines lead from submap origins to nodes. The cyan residuals are barely visible, which is how it should be.*

The *Constraints* marker array contains these namespaces, which you can switch separately:

| Namespace | Color | Meaning |
|:--|:--|:--|
| `Intra constraints` | One color per submap | Links from a submap to the nodes inserted into it |
| `Intra residuals` | Red | Their error after optimization |
| `Inter constraints, same trajectory` | Yellow | Loop closures |
| `Inter residuals, same trajectory` | Cyan | Their error |
| `Inter constraints, different trajectories` | Orange | Matches between trajectories, such as between live data and a loaded map |
| `Inter residuals, different trajectories` | Cyan | Their error |

A **residual** is the gap between where a constraint wants a node and where the node is. Short ones are normal. A few long cyan lines among many short ones point to false loop closures, see [Tuning](tuning.md#global-slam).

Trajectory lines also carry information. A line is solid up to the last node connected to another trajectory, then more transparent up to the last loop closure, and faint after that. The faint part has not been corrected by any loop closure yet. Frozen trajectories are solid.

## The shipped configurations

`cartographer_ros` installs `demo_2d.rviz` and `demo_3d.rviz`, which its launch files use. They have some leftovers from their author's computer:

{: .bug }
> - **Three error messages at startup.** The files refer to `teleop_panel/Teleop`, `wyca_rviz_plugin/Wyca` and `nav2_rviz_plugins/GoalTool`. None is a dependency, and none is needed. Close the messages.
> - **The window may open off-screen.** Its position is saved as x = 3840 with a size of 2560 × 1403. If you don't see it, move it with your window manager, or edit `X`, `Width` and `Height` under *Window Geometry*.
> - **The robot model may stay empty**, because its display uses *Volatile* durability, and `/robot_description` is published only once. Set *Description Topic → Durability Policy* to *Transient Local*.

To get rid of all three, fix them once and save your own copy with *File → Save Config As*. Then start RViz with `rviz2 -d my_robot.rviz`.

## In a namespace

The query service is a global name. If the node runs as `/robot1/cartographer_node`, set both properties: *Topic* to `/robot1/submap_list` and *Submap query service* to `/robot1/submap_query`.

*Source: `cartographer_rviz/src/submaps_display.cpp`, `src/drawable_submap.cpp`, `rviz_plugin_description.xml`, and `cartographer_ros/src/map_builder_bridge.cpp` for the markers. The display was tested on Jazzy with software rendering. Namespaces were not tested.*
