# node_options.h

`node_options.h` declares the `NodeOptions` struct, which carries the
ROS-facing options for the `Node` class. It is implemented in
`src/node_options.cpp`.

## Purpose

`NodeOptions` decouples the Lua configuration from the `Node` constructor.
Options related to the ROS graph (frame ids, topic names, timing, message
timeouts) live here, separate from the `TrajectoryOptions` that configure
Cartographer's SLAM behavior.

## Fields

The struct holds these members, all populated from the Lua configuration:

- **Frame ids**: `map_frame`, `tracking_frame`, `published_frame`,
  `odom_frame` — the TF frame names Cartographer uses for its map, tracking,
  published, and odometry frames.
- **Topic names**: `scan_topic`, `point_cloud_topics` (a vector),
  `imu_topic`, `odom_topic`, `landmark_topic` — the topics subscribed for
  each sensor type.
- **Flags and timing**:
  - `use_odometry` — whether odometry should be used.
  - `num_laser_scans` / `num_multi_echo_laser_scans` — how many of each scan
    type to expect.
  - `num_subdivisions_per_laser_scan` — the number of messages each scan
    topic is split into per `LaserFan3D`.
  - `lookup_transform_timeout_sec` — how long TF lookups may block.
  - `submap_publish_period_sec` — how often the `SubmapList` is published.
  - `pose_publish_period_sec` — how often the tracked pose is published.
  - `trajectory_publish_period_sec` — how often the trajectory node/constraint
    visualization data is published.
  - `bagfile_timestamp_offset_sec` / `bagfile_translate_to_identity_transform`
    — bag-related time handling for offline runs.
  - `start_trajectory_with_default_topics` — whether to start the first
    trajectory using the topic names from the configuration.
  - `collate_landmarks` — whether landmark messages are batched by time.
  - `collect_metrics` — whether metrics (via the `metrics` module) are
    collected.

## API

The header provides:

- A default constructor that sets sane defaults for every field.
- A `CheckVersion` helper that validates the protobuf version.
- `NodeOptions` support for construction directly from an
  `::cartographer::mapping::proto::MapBuilderOptions` via
  `FromMapBuilderOptions` (declared in `node_options.h` as a factory used by
  `LoadOptions`).

The `NodeOptions` is combined with `TrajectoryOptions` (see
`trajectory_options.h`) when the `Node` is created from the Lua
configuration in `node.cpp` and `offline_node.cpp`.
