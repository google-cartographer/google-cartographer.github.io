# ros_map_writing_points_processor.h

`ros_map_writing_points_processor.h` declares the
`RosMapWritingPointsProcessor` class, a Cartographer points processor that
writes the finished map as a ROS map. It is implemented in
`src/ros_map_writing_points_processor.cpp`.

## Purpose

Cartographer's assets writer pipeline processes the points of a finished pose
graph through a chain of configurable "points processors". This processor is
the final stage for the `assets_writer_ros_map.lua` configuration: it takes
the accumulated point cloud (the reconstructed 2D occupancy grid) and writes
it out as a ROS map using the `RosMap` helper.

## Key API

- **`FromDictionary(const FileWriterFactory&, const cartographer::common::LuaParameterDictionary&, PointsProcessor* const next)`** — the factory entry point called by the assets writer from Lua configuration. It reads the `occupancy_grid_*` options from the Lua dictionary and creates the processor.
- **`AddPointCloud(...)` / `AddTrajectory(...)` / `Flush()`** — the points-processor interface. The processor forwards the point cloud to the next processor in the chain and, on `Flush`, produces the final ROS map via `RosMap::WriteFile`.

## Configuration

The processor reads from the Lua configuration the same `occupancy_grid`
parameters used by the online node (resolution, map frame, and tracking
frame), so the resulting map matches the online occupancy grid output. It
produces a PGM image and its YAML map metadata file named after the
`map_filestem` given to the assets writer.
