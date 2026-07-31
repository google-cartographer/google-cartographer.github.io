# src/assets_writer.cpp

`assets_writer.cpp` implements the `AssetsWriter` class declared in
`include/cartographer_ros/assets_writer.h`.

## Construction

The constructor stores the bag filenames, the `.pbstream` pose graph
filename, and the URDF filenames.

## Run

`Run(configuration_directory, configuration_basename)`:

1. **Load the pose graph**: creates a `MapBuilderInterface` (choosing 2D vs
   3D from the `.pbstream`'s `MapBuilderOptions`) and calls `LoadState` with
   the `.pbstream` file.
2. **Read the pipeline configuration**: loads the Lua file from
   `configuration_directory` / `configuration_basename` and parses the
   `pipeline` section, which is a list of points-processor entries (e.g.
   `{action = "write_ply", filename = "out.ply"}`, `{action = "write_ros_map", ...}`).
3. **Build the processor chain**: for each pipeline entry, looks up the
   matching points-processor factory (PLY/XYZ writers, `write_ros_map`,
   `write_occupancy_grid`, etc.) and links them into a chain. The
   `RosMapWritingPointsProcessor` (see `ros_map_writing_points_processor.cpp`)
   is one of these factories.
4. **Replay the bags**: for each bag file, opens a `PlayableBag` and feeds
   every sensor message through a `SensorBridge` bound to the loaded pose
   graph's trajectory builders, so Cartographer can reconstruct the full
   point cloud with the trajectory corrections from the pose graph.
5. **Flush**: calls `Flush()` on the processor chain, which writes the final
   output files (PLY/XYZ point clouds, ROS maps).

## Points Processors

The supported `action` types in the Lua pipeline include:

- `write_ply` / `write_xyz` — write the accumulated point cloud to disk.
- `write_ros_map` — writes a ROS map via `RosMapWritingPointsProcessor`.
- `write_occupancy_grid` — writes a raw occupancy grid image.
- `write_xray_image` — writes a 2D projection image.

Each processor's options (filenames, resolution, frames) come from the Lua
pipeline entries.

## Output Files

Output filenames are built from the bag stem, the pose-graph stem, and the
processor's configured extension (e.g. `backpack_2d.bag.pbstream.xyz`).
