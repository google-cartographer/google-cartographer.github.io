# configuration_files/backpack_2d_localization_evaluation.lua

`backpack_2d_localization_evaluation.lua` is a specialized configuration for
evaluating the accuracy of 2D localization against a reference trajectory.

## Purpose

This configuration runs the same localization pipeline as
`backpack_2d_localization.lua` but adds options used to score localization
quality: it can load a reference pose graph and compare the live trajectory
against the ground-truth trajectory nodes, producing per-node errors that the
development tools (`dev/trajectory_comparison_main.cpp`) can analyze.

## Structure

It includes the base `transform.lua` options and defines the 2D
`map_builder` and `trajectory_builder_2d` settings. The distinguishing
features are the evaluation-specific settings that:

- Keep the loaded reference map's trajectories available for comparison.
- Configure the tracking and map frames so the reference and live
  trajectories are in the same coordinate system.

## Usage

This configuration is used by evaluation scripts and development tooling
rather than by the demo launch files. It is typically run through the offline
node or the gRPC offline node with a bag recorded for evaluation.
