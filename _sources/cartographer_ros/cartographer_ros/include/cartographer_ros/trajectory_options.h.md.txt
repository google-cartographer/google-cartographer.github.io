# trajectory_options.h

`trajectory_options.h` declares the `TrajectoryOptions` struct that carries
the Cartographer SLAM options for a single trajectory. It is implemented in
`src/trajectory_options.cpp`.

## Purpose

While `NodeOptions` (see `node_options.h`) carries ROS graph options,
`TrajectoryOptions` carries everything needed to construct a
`cartographer::mapping::proto::TrajectoryBuilderOptions` — the settings that
govern how Cartographer builds a trajectory from the incoming sensor data.

## Fields

The struct holds:

- **Trajectory builder options**: `trajectory_builder_options` — the
  protobuf options handed to Cartographer's trajectory builder, including the
  laser-scan and point-cloud options, the submaps options, and the pose-graph
  options.
- **Sensor topics**: `topics` — a `TrajectoryOptions::Topics` nested struct
  holding the scan/point-cloud/imu/odometry/landmark topic names used by this
  trajectory.
- **URDF / TF settings**: `urdf_filename`, `tracking_frame`, `published_frame`
  — the robot model and frame names used to build the TF tree and to decide
  which TF lookups the trajectory performs.
- **`use_odometry`** — whether odometry messages are fed to the pose-graph
  constraint computation.

## API

The header provides:

- A default constructor initializing the protobuf options and empty topics.
- A copy constructor.
- A friend declaration for the option-loading machinery used in
  `node.cpp` and `offline_node.cpp`.

`TrajectoryOptions` is populated by `LoadOptions` (in `node.cpp`) from the
Lua configuration files described under `configuration_files/`. The Lua
settings (`map_builder`, `trajectory_builder_2d`, `trajectory_builder_3d`,
`pose_graph` sections) map onto the protobuf options in this struct.
