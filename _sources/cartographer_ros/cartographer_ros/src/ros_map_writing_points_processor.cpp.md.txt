# src/ros_map_writing_points_processor.cpp

`ros_map_writing_points_processor.cpp` implements the
`RosMapWritingPointsProcessor` class declared in
`include/cartographer_ros/ros_map_writing_points_processor.h`.

## FromDictionary

`FromDictionary(file_writer_factory, lua_parameter_dictionary, next)`:

- Reads the `occupancy_grid` Lua table from the pipeline configuration,
  extracting:
  - `resolution` — the grid resolution in meters per cell.
  - `map_frame` / `tracking_frame` — the frames used to compute the map's
    origin.
- Constructs the processor with the `next` points processor in the chain and
  returns it.

## Points-Processor Interface

The class implements Cartographer's `PointsProcessor` interface:

- **`AddPointCloud(point_cloud)`** — forwards the point cloud to the next
  processor in the chain.
- **`AddTrajectory(trajectory)`** — forwards the trajectory to the next
  processor.
- **`Flush()`** — forwards to the next processor, then produces the final
  ROS map:
  1. Uses Cartographer's `ProbabilityGrid` / `MapLimits` logic (from the
     `occupancy_grid` options) to build an occupancy grid from the accumulated
     point cloud.
  2. Converts the grid to a `nav_msgs/OccupancyGrid` message.
  3. Calls `RosMap::WriteFile` with the file stem derived from the pipeline's
     output stem to write the `<stem>.pgm` and `<stem>.yaml` files.

## Output

The files produced (e.g. `backpack_2d.bag.pbstream.ros_map.pgm/.yaml`) are
loadable ROS maps. The file stem comes from the `FileWriterFactory`'s
`GetFilename` logic, so the map name follows the same conventions as the
other assets-writer outputs.
