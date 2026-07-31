# src/ros_map.cpp

`ros_map.cpp` implements the `RosMap` struct declared in
`include/cartographer_ros/ros_map.h`.

## WriteFile

`WriteFile(filepath_stem, nav_msgs/OccupancyGrid)`:

1. **Builds the metadata**: extracts the resolution, origin (x/y/yaw), and
   width/height from the occupancy grid message and fills the
   `nav_msgs/MapMetaData` fields of the `RosMap` struct.
2. **Encodes the pixels**: iterates over the occupancy grid's `data` array
   and converts each cell to a PGM grayscale byte:
   - Occupied cells (positive values) map to dark pixels (low byte).
   - Free cells (0) map to light pixels (high byte).
   - Unknown cells (negative, e.g. -1) map to a mid-gray value.
3. **Writes the PGM image**: writes `<stem>.pgm` in P5 (binary) format with
   the PGM header (`P5`, width, height, max value) followed by the raw pixel
   bytes.
4. **Writes the YAML metadata**: writes `<stem>.yaml` containing the
   `image:`, `resolution:`, `origin:`, `negate:`, and `occupied_thresh` /
   `free_thresh` entries that `map_server` needs to load the map.

## Result

The pair of files (`<stem>.pgm` and `<stem>.yaml`) is a standard ROS map that
can be loaded by `ros2 run nav2_map_server map_server` or similar tools.

## Usage

`RosMap` is called by the assets writer's ROS map points processor
(`ros_map_writing_points_processor.cpp`) and by the pbstream-to-ROS-map tool
(`pbstream_to_ros_map_main.cpp`).
