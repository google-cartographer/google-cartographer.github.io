# configuration_files/backpack_3d_localization.lua

`backpack_3d_localization.lua` is the 3D localization configuration, used to
localize a robot within an existing 3D map.

## Purpose

Like its 2D counterpart (`backpack_2d_localization.lua`), this configuration
runs the 3D SLAM pipeline against a pre-built frozen map loaded from a
`.pbstream` file. The live 3D lidar and IMU data are matched against the
frozen 3D map to determine the robot's pose.

## Structure

The file is similar to `backpack_3d.lua` (same `map_builder` and
`trajectory_builder_3d` settings, expecting `/imu_data`, `/odom`, and
`/points2`) plus the localization settings:

- The loaded map's trajectories are frozen.
- The live trajectory is started against the frozen map.

## Usage

The `demo_backpack_3d_localization.launch.py` launch file uses this
configuration together with a `map_filename` to localize the 3D backpack
within a previously built 3D map.
