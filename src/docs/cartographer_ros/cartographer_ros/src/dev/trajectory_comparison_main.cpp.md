# src/dev/trajectory_comparison_main.cpp

`trajectory_comparison_main.cpp` is the entry point for the
`cartographer_dev_trajectory_comparison` development tool, which compares two
trajectories from Cartographer pose graphs.

## Purpose

This diagnostic tool loads two `.pbstream` pose graphs (or a single pose
graph with two trajectories) and computes per-node differences between the
trajectories. It is used during development to evaluate the quality of a
mapping run by comparing it against a reference trajectory.

## Flags

The executable parses:

- `-pbstream_filename` — the pose graph containing the trajectories.
- `-trajectory_ids` — the two trajectory ids to compare.
- Output flags controlling the format of the comparison report.

## Behavior

1. Parse the flags and install the `RosLogSink`.
2. Load the pose graph(s) from the `.pbstream` file(s).
3. Align the two trajectories (by time) and compute the translation/rotation
   error per node.
4. Print or write a per-node comparison report (timestamps, poses, and
   errors) that can be plotted or inspected.

This is a development/diagnostic tool; it is not part of the runtime mapping
workflow.
