# urdf/backpack_3d.urdf

`backpack_3d.urdf` is the robot model of the 3D Cartographer backpack, a
human-worn device with a 3D lidar and an IMU.

## Frames

The URDF defines the fixed kinematic chain used by Cartographer:

- **`base_link`** — the backpack's base frame (also the tracking frame).
- **`laser`** — the frame of the 3D lidar (`/points2`), fixed to `base_link`.
- **`imu_link`** — the IMU frame, fixed to `base_link`.

All joints are fixed joints with the translation/rotation offsets that relate
the sensor frames to the base frame.

## Usage in Cartographer

The `Node` and `OfflineNode` load this URDF via
`TrajectoryOptions::urdf_filename` to seed the `tf2_ros::Buffer`, so the
`TfBridge` can transform the 3D point cloud and IMU data into the
`tracking_frame`.

The `backpack_3d.lua` configuration's frame values must match the link names
in this URDF.

## References

This URDF is referenced by the 3D demo launch files
(`backpack_3d.launch.py`, `demo_backpack_3d.launch.py`,
`assets_writer_backpack_3d.launch.py`).
