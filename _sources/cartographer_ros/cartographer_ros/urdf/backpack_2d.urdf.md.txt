# urdf/backpack_2d.urdf

`backpack_2d.urdf` is the robot model of the 2D Cartographer backpack, a
human-worn device with a 2D laser scanner and an IMU.

## Frames

The URDF defines the fixed kinematic chain used by Cartographer:

- **`base_link`** — the backpack's base frame (also the tracking frame).
- **`laser`** — the frame of the 2D laser scanner (`horizontal_laser_2d`),
  fixed to `base_link`.
- **`imu_link`** (via `imu_link`) — the IMU frame, fixed to `base_link`.

Each joint in the URDF is a fixed joint with a translation and rotation
between the frames, so the TF tree between the IMU, the laser, and the base
is known statically.

## Usage in Cartographer

The `Node` and `OfflineNode` load this URDF via
`TrajectoryOptions::urdf_filename` and seed the `tf2_ros::Buffer` with the
fixed transforms. The `TfBridge` then uses these transforms to express all
sensor data in the `tracking_frame` (`base_link`).

The `backpack_2d.lua` configuration's `tracking_frame` / `published_frame`
values (`base_link`) must match the link names in this URDF.

## References

This URDF is referenced by the demo launch files
(`backpack_2d.launch.py`, `demo_backpack_2d.launch.py`,
`assets_writer_backpack_2d.launch.py`) and by the gRPC demo launch files.
