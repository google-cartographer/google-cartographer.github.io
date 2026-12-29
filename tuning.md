---
title: Tuning
nav_order: 8
---

# Tuning
{: .no_toc }

Tune in a fixed order: data, local SLAM, global SLAM, speed. [How Cartographer works](how-it-works.md) explains the terms used here.

1. TOC
{:toc}

## Method

**1. Record one bag** that includes fast turns, long corridors and at least one loop. Tune on that bag with the [offline node](offline-node.md), so that every run is comparable. Use `-keep_running` to look at the result in RViz.

**2. Check the data** with [`cartographer_rosbag_validate`](your-robot.md#check-your-data-first). No setting can repair wrong time stamps or a wrong sensor position. In RViz, show the scan in the `odom` frame: walls should stay in place while the robot turns.

**3. Tune local SLAM alone.** Turn off global SLAM, so that you see the raw drift:

```lua
POSE_GRAPH.optimize_every_n_nodes = 0
```

Each *single* submap must be sharp: straight walls, no double lines. Hide the others in the [submaps display](rviz.md#properties). Some drift between submaps is normal.

**4. Tune global SLAM.** Remove that line, and watch the *Constraints* display. Loop closures should appear when the robot returns to a known place, and the map should not jump into a worse shape.

**5. Check the speed** on the real computer, see [Too slow](#too-slow).

Change one option at a time. Read values and defaults in the [2D](config-2d.md), [3D](config-3d.md) and [global](config-global.md) option tables.

## Local SLAM

`TB` stands for `TRAJECTORY_BUILDER_2D` or `TRAJECTORY_BUILDER_3D`.

| Symptom | Likely cause | Fix |
|:--|:--|:--|
| Walls blur or double during turns | The prediction is off, or motion isn't corrected | Use an IMU. Check that `time_increment`, or the point cloud's `time` field, is filled in. Raise `num_subdivisions_per_laser_scan`. |
| Same, and there is no IMU or odometry | Ceres can't correct a large jump | `TB.use_online_correlative_scan_matching = true` |
| Scans snap to wrong places, though odometry is good | The correlative matcher overrides good sensors | Turn it off, or raise its `translation_delta_cost_weight` and `rotation_delta_cost_weight` |
| Map is too short in corridors, or the robot seems stuck | Walls give no information along the corridor, so matching can pull the pose back | Use odometry. Raise `TB.ceres_scan_matcher.translation_weight`. Use a longer `max_range`. |
| Movement follows wrong odometry | Too much trust in the prediction | Lower `translation_weight` and `rotation_weight`, or raise `occupied_space_weight` |
| Pose jitters while standing still | Too much trust in noisy scans | Raise `translation_weight` and `rotation_weight` |
| Submaps are bent inside | Too much drift within one submap | Lower `TB.submaps.num_range_data` |
| Submaps are small and nearly empty | Too few scans in each | Raise `TB.submaps.num_range_data` |
| Robot's own body appears in the map | Points on the robot | Raise `TB.min_range`, or filter the scan |
| People or moved objects leave traces | Free-space rays remove too little evidence | Lower [`miss_probability`](config-2d.md#probability-grid-inserter) a little, for example from 0.49 to 0.45. Too low, and thin objects vanish. |
| Free space is missing in large rooms | `inf` readings are dropped | Set `range_max` in the driver higher than `TB.max_range`, and report "no return" as a value between them. The ray is then cleared up to `missing_data_ray_length`. |
| 2D map from a 3D lidar shows the floor | Height slice is too low | Raise `TRAJECTORY_BUILDER_2D.min_z` |
| 3D map leans or bends upward | Gravity direction is wrong | Check the IMU's mounting angle. Raise `imu_gravity_time_constant`. |
| 3D works at first, then tumbles | Scans are too sparse, or the accumulation is wrong | Set [`num_accumulated_range_data`](robot-3d.md#num_accumulated_range_data) so that one scan covers a full revolution |

**Set the weights by their ratio.** In the Ceres matcher, only the relation between `occupied_space_weight`, `translation_weight` and `rotation_weight` matters. Double or halve, then compare. Small changes are not visible.

**Choose `num_range_data` by distance.** Each submap should be small enough that drift inside it is less than the resolution, but large enough to be recognizable. Its real size depends on the motion filter, which decides how often a scan is inserted.

## Global SLAM

All options start with `POSE_GRAPH.`

| Symptom | Likely cause | Fix |
|:--|:--|:--|
| Loops don't close, and there are no yellow lines | Scores are too low | Lower `constraint_builder.min_score` in steps of 0.05. The log shows score histograms with `log_matches`. |
| Same, and the drift is large | The right place is outside the search window | Raise `fast_correlative_scan_matcher.linear_search_window`, and `constraint_builder.max_constraint_distance` if the loop is long |
| Map suddenly folds or jumps to a wrong shape | False loop closure | Raise `min_score` to 0.6–0.7. Lower `optimization_problem.huber_scale`. |
| Same in buildings with repeating rooms | Rooms look alike | Also make submaps larger, and shrink the search window |
| Loops close, but corners stay slightly double | Loop closures are too weak or too few | Raise `loop_closure_translation_weight` and `loop_closure_rotation_weight`, or `sampling_ratio` |
| Map gets worse after optimizing, though local SLAM is good | Odometry is trusted too much | Lower `odometry_rotation_weight` and `odometry_translation_weight`. Wheel odometry often turns inaccurately, so try rotation first. |
| Corrections arrive late | Optimization runs rarely | Lower `optimize_every_n_nodes` |
| GPS twists the map | Rotation weight with a sensor that has none | Set `fixed_frame_pose_rotation_weight = 0.`, see [GPS](your-robot.md#gps) |
| 3D floor drifts up or down over a loop | Height isn't constrained | Raise `constraint_builder.fast_correlative_scan_matcher_3d.linear_z_search_window`. On flat floors, consider 2D. |

By default, local SLAM and odometry have the same weight in the optimization (`1e5` each). That suits very good odometry. For typical wheel odometry, a useful starting point is to trust its distance a little less, and its rotation much less:

```lua
POSE_GRAPH.optimization_problem.odometry_translation_weight = 1e4
POSE_GRAPH.optimization_problem.odometry_rotation_weight = 1e1
```

`0` for both removes odometry from the optimization and leaves it only to local SLAM, as the shipped `mir-100-mapping.lua` does.

For localization in a saved map, see [Tuning localization](localization.md#tuning-localization).

## Too slow

First find out which half is slow. Start the node with `-collect_metrics`, then:

```bash
ros2 service call /read_metrics cartographer_ros_msgs/srv/ReadMetrics
```

| What you see | What it means |
|:--|:--|
| `…real_time_ratio` below 1 | **Local SLAM** can't keep up. The map lags behind the robot, and data is eventually lost. |
| `…work_queue_delay` grows without end | **Global SLAM** can't keep up. Corrections arrive ever later, and the final optimization takes very long. |

On a robot, a delay that grows and shrinks again is fine.

### Local SLAM

In order of effect:

1. Turn off `use_online_correlative_scan_matching`, or shrink its `linear_search_window` and `angular_search_window`. It is by far the most expensive part.
2. Raise `voxel_filter_size`, for example from 0.025 to 0.05. For 3D, 0.15 is the default.
3. Lower `max_range`, or skip scans with `rangefinder_sampling_ratio`.
4. Raise `submaps.grid_options_2d.resolution`. In 3D, raise `high_resolution` and `low_resolution`.
5. Lower the adaptive voxel filter's `min_num_points`, or raise its `max_length`.

### Global SLAM

1. Lower `constraint_builder.sampling_ratio`, for example from 0.3 to 0.03 in large maps.
2. Raise `optimize_every_n_nodes`.
3. Raise `MAP_BUILDER.num_background_threads` up to the number of CPU cores.
4. Raise `submaps.num_range_data`. Fewer submaps means fewer searches.
5. Create fewer nodes, by raising the motion filter's limits.
6. Raise `constraint_builder.min_score`, and shrink the search windows and `max_constraint_distance`.
7. With odometry above 50 Hz, set [`pose_graph_odometry_motion_filter`](config-global.md#trajectory-builder).
8. Lower `global_sampling_ratio` when several trajectories are not connected.

For the final optimization at the end, lower `max_num_final_iterations`.

### Memory

Memory grows with the number of submaps and nodes. A coarser resolution and larger submaps help most. For endless mapping of the same area, use the [overlapping submaps trimmer](config-global.md#overlapping-submaps-trimmer).

## Measuring local SLAM

Two [core tools](installation.md#core-command-line-tools) measure how far local SLAM drifts, without external ground truth. They treat an optimized map's loop closures as the truth, and compare another run with them.

**1.** Make a good map as usual, and extract reference relations from it:

```bash
cartographer_autogenerate_ground_truth \
  -pose_graph_filename good.pbstream -output_filename relations.pbstream \
  -min_covered_distance 20
```

**2.** Run local SLAM alone on the same bag. Because the offline node always finishes with an optimization, also stop it from finding loops:

```lua
include "my_robot_2d.lua"
POSE_GRAPH.optimize_every_n_nodes = 0
POSE_GRAPH.constraint_builder.min_score = 1.
return options
```

**3.** Compare:

```bash
cartographer_compute_relations_metrics \
  -relations_filename relations.pbstream -pose_graph_filename local_only.pbstream
```

```text
Abs translational error 0.11752 +/- 0.04697 m
```

It also prints the squared error and the rotational errors. Lower is better. Repeat steps 2 and 3 with each change.

| Flag of `cartographer_autogenerate_ground_truth` | Default | Effect |
|:--|:--|:--|
| `-pose_graph_filename` | **required** | Optimized map. It must contain **only one trajectory**. |
| `-output_filename` | **required** | Where to write the relations |
| `-min_covered_distance` | `100` | Use only loops at least this long, in meters. Lower it for short recordings, or no relations are found. |
| `-outlier_threshold_meters` | `0.15` | Ignore loop closures that disagree with the map by more than this |
| `-outlier_threshold_radians` | `0.02` | The same for rotation |

| Flag of `cartographer_compute_relations_metrics` | Default | Effect |
|:--|:--|:--|
| `-relations_filename` | **required** | Output of the first tool |
| `-pose_graph_filename` | **required** | Map to judge |
| `-write_relation_metrics` | `false` | Also write each relation's error to `<pose_graph_filename>.relation_metrics.csv` |
| `-read_text_file_with_unix_timestamps` | `false` | Read relations from a text file, in the format of the published datasets |

*Sources, in the core library: `ground_truth/`, `mapping/internal/2d/scan_matching/`, `mapping/internal/constraints/constraint_builder_2d.cc`, `mapping/internal/optimization/`. The two tools were tested. The symptom tables follow from what each option does in the code, and were not tested one by one.*
