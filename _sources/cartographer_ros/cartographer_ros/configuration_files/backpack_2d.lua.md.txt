# configuration_files/backpack_2d.lua

`backpack_2d.lua` is the standard 2D SLAM configuration for the Cartographer
backpack robot, used by `cartographer_node` for online mapping and by the
demo launch files.

## Structure

The file includes the shared `transform.lua` (for the `pose_graph` and
`trajectory_builder_2d` base options) and defines:

- **`map_builder`**: enables the 2D trajectory builder
  (`use_trajectory_builder_2d = true`) and leaves the 3D builder disabled.
- **`map_frame` / `tracking_frame` / `published_frame` / `odom_frame`**: the
  TF frames used by the node (map, `base_link`, `base_link`, `odom`).
- **`trajectory_builder_2d`**: the 2D trajectory builder options, including
  the `use_imu_data` flag (true) and the `submaps` settings.
- **`pose_graph`**: the pose-graph optimizer options (shared from
  `transform.lua`).

## Sensor Topics

The node options set the expected sensor topics:

- `imu_topic` — `/imu_data`
- `odom_topic` — `/odom`
- `scan_topic` — `/scan` (one laser scan; `num_laser_scans = 1`)

## Usage

This configuration is loaded by:

- `launch/backpack_2d.launch.py` — online mapping demo.
- `launch/demo_backpack_2d.launch.py` — demo that also starts RViz.
- The offline node when given `backpack_2d.lua` as the configuration
  basename.

It expects the sensor topics and the TF frames (from `backpack_2d.urdf`) to
be present, and produces a 2D map in the map frame.
