# configuration_files/demo_3d.rviz

`demo_3d.rviz` is the RViz configuration used by the 3D demo launch files.

## Purpose

It sets up an RViz view for visualizing a 3D Cartographer run: the 3D point
cloud, the 3D submaps, the trajectory, and the TF frames.

## Displays

The configuration enables displays for:

- The map grid and TF (`tf`) display for the map/odom/base_link/sensor frames.
- The 3D point cloud (`PointCloud2`) from the `/points2` topic.
- The Cartographer submap list (`SubmapList`) for the 3D map being built.
- The trajectory nodes and constraints (`TrajectoryNodeList` /
  `ConstraintList`).
- The `tracked_pose` marker.

The camera and view settings are configured for a 3D perspective view of the
environment so the reconstructed 3D map is visible.

## Usage

The RViz config is referenced by `demo_backpack_3d.launch.py` and
`demo_backpack_3d_localization.launch.py` via
`FindPackageShare('cartographer_ros')`.
