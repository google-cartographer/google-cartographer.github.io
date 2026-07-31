# configuration_files/assets_writer_backpack_2d_ci.lua

`assets_writer_backpack_2d_ci.lua` is a reduced version of the 2D assets
writer pipeline intended for continuous-integration (CI) runs.

## Purpose

The full `assets_writer_backpack_2d.lua` pipeline can be slow because it
writes large PLY/XYZ files. This configuration keeps the pipeline minimal so
that CI jobs can verify the assets-writer code path quickly without producing
large outputs.

## Pipeline

The `pipeline` section contains a single `write_ros_map` action (plus the
minimal coloring), producing only the ROS map files
(`.pgm`/`.yaml`) from the pose graph. This exercises the
`RosMapWritingPointsProcessor` path with the least output.

## Usage

This configuration is used by automated tests and CI scripts that invoke
`cartographer_assets_writer` with
`-configuration_basename assets_writer_backpack_2d_ci.lua`. It is not used
by the demo launch files.
