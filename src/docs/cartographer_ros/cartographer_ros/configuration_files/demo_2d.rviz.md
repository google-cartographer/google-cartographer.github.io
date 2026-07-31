# configuration_files/demo_2d.rviz

`demo_2d.rviz` is the RViz configuration used by the 2D demo launch files.

## Purpose

It sets up an RViz view that visualizes the output of a 2D Cartographer run:
the point cloud, the submaps, the trajectory, and the TF frames.

## Displays

The configuration enables displays for:

- The map grid and TF (`tf`) display, showing the `map`, `odom`,
  `base_link`, and sensor frames.
- The laser scan point cloud (`PointCloud2` / `LaserScan`) from the
  `horizontal_laser_2d`/`scan` topic.
- The Cartographer submap list (`SubmapList`), which renders the map being
  built.
- The trajectory nodes and pose-graph constraints
  (`TrajectoryNodeList` / `ConstraintList`), showing the optimized
  trajectory.
- The `tracked_pose` marker.

The view settings (position, orientation, background color) are tuned for
the backpack demo so the map and robot are visible immediately when the demo
starts.

## Usage

The RViz config is referenced by `demo_backpack_2d.launch.py`,
`demo_backpack_2d_localization.launch.py`, `visualize_pbstream.launch.py`,
and `offline_mir_100_rviz.launch.py` via `FindPackageShare('cartographer_ros')`.
