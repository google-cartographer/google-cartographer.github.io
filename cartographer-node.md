---
title: cartographer_node
parent: ROS API reference
nav_order: 1
---

# cartographer_node
{: .no_toc }

Runs SLAM or localization on live sensor data. The ROS node name is `cartographer_node`.

1. TOC
{:toc}

## Command-line flags

| Flag | Type | Default | Effect |
|:--|:--|:--|:--|
| `-configuration_directory` | string | **required** | First directory to search for Lua files. The core library's directory comes second. |
| `-configuration_basename` | string | **required** | Lua file to load, without a directory. |
| `-load_state_filename` | string | `""` | Load this `.pbstream` file at the start. The name must end in `.pbstream`. |
| `-load_frozen_state` | bool | `true` | Load it as a frozen map that is not changed. With `false`, its trajectories are optimized together with new data. |
| `-start_trajectory_with_default_topics` | bool | `true` | Start mapping at once. With `false`, nothing happens until `start_trajectory` is called. |
| `-save_state_filename` | string | `""` | Save the state to this file when the node shuts down. |
| `-collect_metrics` | bool | `false` | Collect run-time metrics for the `read_metrics` service. |

*Source: `src/node_main.cpp`.*

## ROS parameters

The node reads none of its own. `use_sim_time` is the only standard parameter that matters: set it to `true` in simulation, or when playing a bag.

SLAM settings are not parameters either. They are in the [Lua configuration](configuration.md), which is read once at the start.

## Subscribed topics

The configuration decides which topics exist. All subscriptions use sensor-data QoS: best effort, volatile, keep last 5.

| Topic | Type | Subscribed when |
|:--|:--|:--|
| `scan`, or `scan_1`, `scan_2`… | `sensor_msgs/msg/LaserScan` | `num_laser_scans` ≥ 1 |
| `echoes`, or `echoes_1`, `echoes_2`… | `sensor_msgs/msg/MultiEchoLaserScan` | `num_multi_echo_laser_scans` ≥ 1 |
| `points2`, or `points2_1`, `points2_2`… | `sensor_msgs/msg/PointCloud2` | `num_point_clouds` ≥ 1 |
| `imu` | `sensor_msgs/msg/Imu` | 3D, or `TRAJECTORY_BUILDER_2D.use_imu_data` |
| `odom` | `nav_msgs/msg/Odometry` | `use_odometry` |
| `fix` | `sensor_msgs/msg/NavSatFix` | `use_nav_sat` |
| `landmark` | `cartographer_ros_msgs/msg/LandmarkList` | `use_landmarks` |

[Your own robot](your-robot.md#sensors) describes what each message must contain.

{: .note }
> In ROS 1, the node warned you after a few seconds if nobody was publishing an expected topic. In ROS 2 that check is an empty function, so you get no warning. Use `ros2 node info /cartographer_node` and `ros2 topic hz` to check.

*Source: `src/node.cpp` (`LaunchSubscribers`), `include/cartographer_ros/node_constants.h`.*

## Published topics

All use reliable, volatile QoS with a depth of 10.

| Topic | Type | Contents | Rate |
|:--|:--|:--|:--|
| `submap_list` | [`cartographer_ros_msgs/msg/SubmapList`](messages.md#submaplist) | Pose and version of every submap | `submap_publish_period_sec` |
| `scan_matched_points2` | `sensor_msgs/msg/PointCloud2` | The latest scan at its matched position, in `map_frame` | Once per scan, only with a subscriber |
| `tracked_pose` | `geometry_msgs/msg/PoseStamped` | Pose of `tracking_frame` in `map_frame` | `pose_publish_period_sec`. Only exists if `publish_tracked_pose` is true. |
| `trajectory_node_list` | `visualization_msgs/msg/MarkerArray` | Path of each trajectory, for RViz | `trajectory_publish_period_sec`, only with a subscriber |
| `landmark_poses_list` | `visualization_msgs/msg/MarkerArray` | Landmark positions, for RViz | `trajectory_publish_period_sec`, only with a subscriber |
| `constraint_list` | `visualization_msgs/msg/MarkerArray` | Pose graph constraints, for RViz | Every 0.5 s, only with a subscriber |

*Source: `src/node.cpp`, `src/map_builder_bridge.cpp`.*

## Services

| Service | Type | Purpose |
|:--|:--|:--|
| `start_trajectory` | [`StartTrajectory`](messages.md#starttrajectory) | Start a trajectory, optionally from a known pose |
| `finish_trajectory` | [`FinishTrajectory`](messages.md#finishtrajectory) | Stop a trajectory |
| `write_state` | [`WriteState`](messages.md#writestate) | Save a `.pbstream` |
| `get_trajectory_states` | [`GetTrajectoryStates`](messages.md#gettrajectorystates) | List trajectories and their states |
| `trajectory_query` | [`TrajectoryQuery`](messages.md#trajectoryquery) | Get the path of a trajectory |
| `submap_query` | [`SubmapQuery`](messages.md#submapquery) | Get the image of one submap |
| `read_metrics` | [`ReadMetrics`](messages.md#readmetrics) | Get run-time metrics |

All types are in `cartographer_ros_msgs/srv`. The node also offers `tf2_frames` (`tf2_msgs/srv/FrameGraph`), which comes from tf2.

*Source: `src/node.cpp`.*

## TF

### Required transforms

| From | To | Used for |
|:--|:--|:--|
| Each sensor message's `header.frame_id` | `tracking_frame` | Sensor data, at the time of the message |
| Odometry's `child_frame_id` | `tracking_frame` | Odometry |
| `published_frame` | `tracking_frame` | Publishing the result, at the time of the last matched scan |

If one is missing, the node logs a warning and drops that message. `lookup_transform_timeout_sec` sets how long it waits.

### Provided transforms

| Transform | When |
|:--|:--|
| `map_frame → published_frame` | `provide_odom_frame = false` |
| `map_frame → odom_frame` and `odom_frame → published_frame` | `provide_odom_frame = true` |

Nothing is broadcast if `publish_to_tf` is false. The rate is `pose_publish_period_sec`, 200 Hz in most shipped files, and transforms are stamped with the current time.

A transform is only sent when its time stamp has changed. So when a bag ends and `/clock` stops, these transforms stop too, and tools started afterwards can't see the `map` frame.

*Source: `src/node.cpp` (`PublishLocalTrajectoryData`), `src/sensor_bridge.cpp`, `src/tf_bridge.cpp`, `src/map_builder_bridge.cpp`.*

## Shutdown

On Ctrl-C, the node finishes all trajectories, runs the final optimization, and then saves the state if `-save_state_filename` is set.

{: .warning }
> `ros2 launch` sends SIGTERM 5 seconds after Ctrl-C, and kills the process 5 seconds after that. A large map may need longer, and is then lost. Give the node more time with `sigterm_timeout='120'` and `sigkill_timeout='120'` in its launch `Node(...)`, or save with `write_state` before stopping.

## Metrics

With `-collect_metrics`, `read_metrics` returns these families. For `2d` there is a matching `3d` family. Only the ones for the mode in use change.

| Family | Meaning |
|:--|:--|
| `collator_input_total` | Sensor messages received |
| `mapping_2d_local_trajectory_builder_latency` | Time from one local SLAM result to the next |
| `mapping_2d_local_trajectory_builder_real_time_ratio` | Sensor time divided by wall time. Below 1 means local SLAM can't keep up. |
| `mapping_2d_local_trajectory_builder_cpu_real_time_ratio` | Sensor time divided by CPU time |
| `mapping_2d_local_trajectory_builder_scores` | Scores of the correlative scan matcher |
| `mapping_2d_local_trajectory_builder_costs` | Final costs of the Ceres scan matcher |
| `mapping_2d_local_trajectory_builder_residuals` | Distance and angle between prediction and result |
| `mapping_3d_local_trajectory_builder_voxel_filter_fraction`, `…_scan_matcher_fraction`, `…_insert_into_submap_fraction` | 3D only. Share of sensor time spent on each step. |
| `mapping_2d_pose_graph_work_queue_delay` | Age of the oldest waiting item, in seconds. If it keeps growing, global SLAM can't keep up. |
| `mapping_2d_pose_graph_work_queue_size` | Items waiting |
| `mapping_2d_pose_graph_constraints` | Constraints in the pose graph |
| `mapping_2d_pose_graph_submaps` | Submaps in the pose graph |
| `mapping_constraints_constraint_builder_2d_constraints` | Constraints searched for, and found |
| `mapping_constraints_constraint_builder_2d_scores` | Scores of loop closures |
| `mapping_constraints_constraint_builder_2d_queue_length` | Constraint searches waiting |
| `mapping_constraints_constraint_builder_2d_num_submap_scan_matchers` | Submaps prepared for searching |
| `mapping_global_trajectory_builder_local_slam_results` | Scans matched, and scans inserted |

*Source: `RegisterMetrics` functions in the core library.*
