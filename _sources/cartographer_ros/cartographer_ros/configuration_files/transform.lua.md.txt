# configuration_files/transform.lua

`transform.lua` defines the shared pose-graph and trajectory-builder base
options that the other configuration files include.

## Purpose

Most Cartographer configurations repeat the same pose-graph optimizer and
trajectory-builder sub-options. `transform.lua` centralizes those settings so
each robot configuration can `include "transform.lua"` and only override the
robot-specific parts.

## Content

The file defines:

- **`pose_graph`**: the pose-graph optimizer options, including the global
  constraint-based optimizer settings (optimization problem type, solver,
  loop closure options, max iterations).
- **`trajectory_builder_2d`** / **`trajectory_builder_3d`**: the base
  trajectory-builder sub-options (laser-scan and submap settings) that the
  robot configs build on.
- **`TRAJECTORY_BUILDER_2D` / `TRAJECTORY_BUILDER_3D`** style helper
  tables used by the individual configs.

## Usage

Each robot-specific configuration (e.g. `backpack_2d.lua`,
`backpack_3d.lua`, `pr2.lua`, `revo_lds.lua`, `taurob_tracker.lua`,
`mir-100-mapping.lua`) begins by including this file and then overrides the
`map_builder`, frame ids, and sensor-topic settings. Changes here affect all
configurations that include it.
