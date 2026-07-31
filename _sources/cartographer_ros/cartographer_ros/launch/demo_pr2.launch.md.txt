# launch/demo_pr2.launch

`demo_pr2.launch` is a legacy ROS 1 launch file that demonstrates 2D SLAM
with the PR2 robot.

## Purpose

This is the classic Cartographer PR2 demo, kept for compatibility with the
ROS 1 launch system. It runs the PR2 mapping pipeline using the
`pr2.lua` configuration.

## Nodes

- **`cartographer_node`** — started with `-configuration_basename pr2.lua`,
  remapping `scan` to `/base_scan`.
- **`cartographer_occupancy_grid_node`** — publishes the occupancy grid at
  0.05 m resolution.
- **`tf_remove_frames.py`** — a helper that removes the `map` and
  `odom_combined` frames from the TF tree (remapped from `tf_out` to `/tf`).
- **`rviz`** — opens `configuration_files/demo_2d.rviz`.
- **`playbag`** — plays the given `bag_filename` with `--clock`, remapping
  `tf` to `tf_in` for the frame-removal helper.

## Usage

```sh
roslaunch cartographer_ros demo_pr2.launch bag_filename:=/path/to/pr2.bag
```

Note: this file uses ROS 1 syntax and is not a ROS 2 launch file; the
ROS 2 equivalent is the `.launch.py` files above.
