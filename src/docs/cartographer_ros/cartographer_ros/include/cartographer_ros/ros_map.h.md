# ros_map.h

`ros_map.h` declares the `RosMap` struct, a small helper that writes a
Cartographer submap occupancy grid to a PGM image file and its YAML
accompanying map-metadata file. It is implemented in `src/ros_map.cpp`.

## Purpose

When the occupancy grid node or the assets writer converts a Cartographer map
into a ROS map, the result is a `nav_msgs::OccupancyGrid`. On disk, ROS map
servers expect a `nav_msgs::MapMetaData` plus a PGM image and a YAML file.
`RosMap` produces those files from an in-memory occupancy grid.

## Fields

The struct holds the outputs of the conversion:

- **`meta_data`** — a `nav_msgs::msg::MapMetaData` describing the map's
  resolution, dimensions, and origin.
- **`pixels`** — the raw byte array of PGM pixel values for the occupancy grid.
- **`width` / `height`** — the dimensions of the grid.

## Behavior

The class provides:

- **`WriteFile(const std::string& filepath_stem, const nav_msgs::msg::OccupancyGrid&)`** — writes the map to disk as `<stem>.pgm` and `<stem>.yaml`. The PGM is written in P5 (binary grayscale) format, and the YAML file records the resolution, origin, and image filename so that `map_server` can load it.
- The PGM bytes are produced from the occupancy grid's `data` array, mapping the [-1, 100] occupancy range to grayscale values.

## Usage

`RosMap` is used by the assets writer's ROS map points processor
(`ros_map_writing_points_processor.h`) and by the pbstream-to-ROS-map tool
(`pbstream_to_ros_map_main.cpp`) to emit loadable ROS maps.
