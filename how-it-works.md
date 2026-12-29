---
title: How it works
nav_order: 9
---

# How Cartographer works
{: .no_toc }

This page explains just enough of the algorithm to make the [tuning advice](tuning.md) and the [option names](configuration.md) understandable. The original paper covers the 2D case in full: Hess, Kohler, Rapp and Andor, *Real-Time Loop Closure in 2D LIDAR SLAM*, ICRA 2016.

1. TOC
{:toc}

## The two halves

**Local SLAM** (the front end) matches each new scan against a small, recent piece of map called a **submap**. It runs in the foreground, gives you a smooth pose quickly, and slowly drifts.

**Global SLAM** (the back end) runs in background threads. It looks for places the robot has seen before (**loop closures**), and shifts whole submaps so that everything fits together. This removes the drift, but it can make the pose jump.

```text
range data ─► filter ─► scan match ─► motion filter ─► submaps
IMU, odometry ─► pose extrapolator ─┘                    │
                                                         ▼
odometry, GPS, landmarks ───────────► pose graph ◄─ nodes + constraints
                                          │
                                          ▼
                             corrected submap and node poses
```

Local SLAM makes good submaps, and global SLAM ties them together. When something is wrong, first find out which half is to blame. A bent wall *inside one submap* is a local SLAM problem. Good submaps that are misplaced relative to each other are a global SLAM problem.

## Coordinate frames

Local SLAM works in a *local map frame* that never jumps. Global SLAM maintains one transform per trajectory from that local frame to the *global map frame*. When a loop closes, only this transform and the submap poses change.

In TF, the global frame is `map_frame`. With `provide_odom_frame = true`, the local frame is published as `odom_frame`. That is why `odom → base_link` is smooth and `map → odom` jumps. See [TF frames](your-robot.md#tf-frames).

## Local SLAM

### From messages to one scan

1. **Subdivision.** The ROS node splits each laser message into `num_subdivisions_per_laser_scan` pieces, so that points measured at different times get different poses.
2. **Merging sensors.** With several range sensors, points are merged in time order. Nothing is processed until *every* configured sensor has delivered data.
3. **Range filter.** Returns closer than `min_range` are dropped. In 2D, a return beyond `max_range` becomes a free-space ray of length `missing_data_ray_length`. 2D also drops points outside `min_z` to `max_z`.
4. **Accumulation.** `num_accumulated_range_data` pieces form one scan. Every point is placed using the pose predicted for its own time, which corrects motion distortion.
5. **Voxel filter.** One randomly chosen point is kept in each cube of size `voxel_filter_size`.
6. **Adaptive voxel filter.** For matching only, the scan is thinned again. The filter picks the largest voxel size, up to `max_length`, that still leaves `min_num_points`.

A laser reading of `inf` or `NaN` is dropped before step 3, because it is not between the message's `range_min` and `range_max`. It therefore does *not* clear free space.

### Predicting the pose

The **pose extrapolator** guesses where the robot is when the scan ends:

- **Translation** comes from odometry if available, otherwise from the velocity between the last two poses.
- **Rotation** comes from the IMU gyroscope if available, then odometry, then the last angular velocity.
- **Gravity direction** comes from the IMU accelerometer, averaged over `imu_gravity_time_constant` seconds. In 2D it levels tilted scans. In 3D it is essential, which is why 3D requires an IMU.

### Matching the scan

The **Ceres scan matcher** starts at the prediction and slides the scan until its points lie on occupied cells. It balances three costs:

| Cost | Weight | Meaning |
|:--|:--|:--|
| Points should lie on occupied cells | `occupied_space_weight` | Trust the range sensor |
| Don't move from the predicted position | `translation_weight` | Trust the predicted translation |
| Don't turn from the predicted heading | `rotation_weight` | Trust the predicted rotation |

It is precise, but it only finds the nearest good fit. If the prediction is off by much more than the grid resolution, it settles in the wrong place.

The **real-time correlative scan matcher** solves that. When you set `use_online_correlative_scan_matching = true`, it first tries every pose in a small search window and hands the best one to Ceres. It rescues robots with poor or no odometry and IMU data, at a high CPU cost. In effect it overrides the other sensors wherever the scan has clear structure.

### Building submaps

A matched scan is inserted only if the **motion filter** says something changed: more than `max_time_seconds`, `max_distance_meters` or `max_angle_radians` since the last inserted scan. Each inserted scan also becomes a **node** in the pose graph.

Two submaps are active at any time. New scans go into both, but matching uses the older one. A new submap starts every `num_range_data` insertions, and a submap is *finished* after twice that number. So every submap overlaps half of the previous one.

A 2D submap is a grid of occupancy probabilities, clamped to 0.1–0.9. Each hit multiplies a cell's odds by the odds of `hit_probability`, and each ray passing through multiplies them by the odds of `miss_probability`. A 3D submap keeps two grids: a fine one for nearby points and a coarse one for the full range.

## Global SLAM

The **pose graph** contains nodes, submaps, and **constraints** that say "node N should sit at this pose relative to submap S".

- **Intra-submap constraints** link each node to the two submaps it was inserted into. They come free with local SLAM.
- **Inter-submap constraints** are the loop closures. They must be searched for.

### Searching for loop closures

Only finished submaps are searched. Each new node is compared with all finished submaps, and each newly finished submap is compared with all older nodes.

1. Pairs further apart than `max_constraint_distance` are skipped.
2. Only a fraction `sampling_ratio` of the remaining pairs is tried.
3. The **fast correlative scan matcher** searches a window around the current estimate, using branch and bound to discard bad regions quickly.
4. If the score exceeds `min_score`, Ceres refines the match and the constraint is added.

The score is the mean occupancy probability under the scan's points.

If the node and the submap belong to different trajectories that have not been connected in the last `global_constraint_search_after_n_seconds`, the *whole* submap is searched instead. That is much more expensive, so it is sampled with `global_sampling_ratio` and uses the stricter `global_localization_min_score`. This is how a robot finds itself in a loaded map.

### Optimizing

After every `optimize_every_n_nodes` nodes, the solver moves submaps and nodes to minimize the total disagreement between:

- intra- and inter-submap constraints
- local SLAM's motion between consecutive nodes
- odometry's motion between consecutive nodes
- GPS positions and landmark observations
- in 3D, IMU rotation and acceleration

Inter-submap constraints and landmarks pass through a **Huber loss**, which limits the damage a single wrong match can do. `huber_scale` sets where that limiting begins: smaller values ignore outliers more strongly.

When all trajectories have finished, a **final optimization** runs with `max_num_final_iterations` iterations. It polishes the result and need not be fast.

## Trajectories

A **trajectory** is one continuous run of sensor data. One node can hold several: from successive sessions, from several robots, or loaded from a file. Each is in one of four states:

| State | Meaning |
|:--|:--|
| `ACTIVE` | Receiving data |
| `FINISHED` | No more data, but still adjusted by optimization |
| `FROZEN` | Fixed in place. Other trajectories are matched against it. |
| `DELETED` | Removed. Not written when saving. |

*Sources, in the core library under `cartographer/`: `mapping/internal/2d/local_trajectory_builder_2d.cc`, `mapping/internal/3d/local_trajectory_builder_3d.cc`, `mapping/pose_extrapolator.cc`, `mapping/internal/2d/pose_graph_2d.cc`, `mapping/internal/constraints/constraint_builder_2d.cc`, `mapping/internal/optimization/optimization_problem_2d.cc` and `optimization_problem_3d.cc`, `mapping/2d/submap_2d.cc`, `sensor/internal/voxel_filter.cc`. In `cartographer_ros`: `src/msg_conversion.cpp`, `src/sensor_bridge.cpp`.*
