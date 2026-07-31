# src/node_options.cpp

`node_options.cpp` implements the option-loading logic for `NodeOptions`
(declared in `include/cartographer_ros/node_options.h`).

## Loading from Lua

The key function is `LoadOptions`, which populates a `NodeOptions` from a
Cartographer Lua configuration dictionary:

- **`MapBuilderOptions`**: reads the `map_builder` section of the Lua config
  and calls `CreateMapBuilderOptions`, setting `use_trajectory_builder_2d` /
  `use_trajectory_builder_3d` from the `map_builder.use_trajectory_builder_2d`
  / `use_trajectory_builder_3d` entries.
- **Frame ids**: `map_frame`, `tracking_frame`, `published_frame`,
  `odom_frame` are read from the config; each falls back to the default from
  `node_constants.h` if absent.
- **Topic names**: `scan_topic` (defaults to the `kDefaultScanTopic` constant),
  `point_cloud_topics` (a list), `imu_topic`, `odom_topic`, and
  `landmark_topic`.
- **Flags**: `use_odometry`, `num_laser_scans`, `num_multi_echo_laser_scans`,
  `num_subdivisions_per_laser_scan`, `start_trajectory_with_default_topics`,
  `collate_landmarks`, and `collect_metrics`.
- **Timing**: `lookup_transform_timeout_sec`, `submap_publish_period_sec`,
  `pose_publish_period_sec`, `trajectory_publish_period_sec`, and the
  bagfile offset/translate flags.

## Defaults

For every field, the loader first assigns the documented default (from
`node_constants.h` or from the struct's own default constructor) and then
overrides it if the Lua dictionary provides the key. This means a minimal
configuration only needs the fields the user wants to change.

## Validation

After loading, the function checks consistency (e.g. that either the 2D or
3D trajectory builder is enabled) and logs warnings when the configuration
requests features that are not available.
