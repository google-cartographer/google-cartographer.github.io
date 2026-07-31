# configuration_files/backpack_2d_localization.lua

`backpack_2d_localization.lua` is the 2D localization configuration, used to
localize a robot within an existing map instead of building a new one.

## Purpose

Localization uses the same 2D SLAM pipeline as `backpack_2d.lua`, but the
map is provided upfront: a previously built `.pbstream` pose graph is loaded
(with frozen trajectories) and the robot runs a new trajectory that matches
the live sensor data against that frozen map.

## Structure

The file is similar to `backpack_2d.lua` (same `map_builder` and
`trajectory_builder_2d` settings), with the addition of settings that support
localization:

- A `trajectory_builder_2d` section that expects the same sensor topics
  (`/imu_data`, `/odom`, `/scan`).
- Options that make the loaded map's trajectories frozen so the live
  trajectory is localized against them.

## Usage

The `demo_backpack_2d_localization.launch.py` launch file uses this
configuration together with a `map_filename` (the `.pbstream` to localize
against). The node loads the pose graph and then localizes the robot within
it using the live laser/IMU/odometry data.
