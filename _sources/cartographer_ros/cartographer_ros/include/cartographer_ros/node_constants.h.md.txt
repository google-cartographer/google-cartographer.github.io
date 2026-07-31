# node_constants.h

`node_constants.h` defines compile-time constants shared by the node
implementation and its executables. It is implemented in
`src/node_constants.cpp`.

## Purpose

The header centralizes the fixed names, defaults, and timing values used
throughout the ROS-facing code so they are defined once and reused. This
avoids scattering magic strings and numbers across `node.cpp`,
`node_main.cpp`, `offline_node.cpp`, and the other node executables.

## Constants

The header defines:

- **Topic name constants**: the default names for the Cartographer-specific
  published topics, including the submap list, submap geometry, landmarks,
  trajectory node list, and constraint list topics, plus the internal
  submap/landmark publisher topic names.
- **Frame name constants**: the default TF frame ids used by the node when
  the configuration does not specify them (map, tracking, published, and
  odometry frames).
- **Timing defaults**: the default publish periods (submap list period,
  pose publish period, trajectory publish period) and the default TF lookup
  timeout.
- **Scan handling defaults**: the default number of laser scans, multi-echo
  laser scans, and subdivisions per laser scan used when the configuration
  does not override them.
- **Default topics struct**: a `NodeDefaults` struct and helper constants
  that mirror the `NodeOptions` defaults so the executables can fall back to
  documented values.

## Usage

The constants are consumed by `LoadOptions` in `node.cpp`, which fills
`NodeOptions` fields with these defaults before applying the Lua
configuration values. The executables (e.g. `node_main.cpp`,
`offline_node_main.cpp`) also reference the constants for defaults such as
the default configuration file names and the default bag-file handling flags.
