# assets_writer.h

`assets_writer.h` declares the `AssetsWriter` class, which post-processes a
finished Cartographer pose graph into assets such as point clouds and maps.
It is implemented in `src/assets_writer.cpp`.

## Purpose

Once an offline mapping run has produced a serialized pose graph
(`.pbstream` file), `AssetsWriter` runs Cartographer's assets-writer pipeline
on it. The pipeline replays the original bag files through the pose graph and
pushes the resulting point cloud through a chain of points processors
configured by a Lua file, producing output such as:

- Point clouds in PLY / XYZ format (with colors).
- 2D and 3D occupancy grids and ROS maps.
- XYZ/PLY reconstructions of the environment.

It is the engine behind the `cartographer_assets_writer` executable and the
`assets_writer_*.launch.py` files.

## Key API

The header declares:

- **`AssetsWriter(const std::vector<std::string>& bag_filenames, const std::string& pose_graph_filename, const std::vector<std::string>& urdf_filenames)`** — the constructor receives the bag files to replay, the `.pbstream` pose graph to use, and the URDF files for the fixed-frame transforms.
- **`Run(const std::string& configuration_directory, const std::string& configuration_basename)`** — runs the assets pipeline. It:
  1. Loads the `.pbstream` pose graph.
  2. Reads the Lua pipeline configuration from the given directory/basename.
  3. Constructs the points-processor chain from the Lua dictionary.
  4. Replays the bag files through the pose graph (using a `PlayableBag` per bag), feeding each measurement to the trajectory builders and pushing the resulting range data through the processor chain.
  5. Flushes the processors to write the final output files.
- **`GetProcessors()`** — returns the configured points processors (used by tests).

## Output

The output filenames (e.g. `backpack_2d.bag.pbstream.xyz.ply`) are derived
from the bag filename, the pose graph stem, and the extension configured by
the points processors. The supported processors include PLY/XYZ writers, the
ROS map writer (`RosMapWritingPointsProcessor`, see
`ros_map_writing_points_processor.h`), and the occupancy-grid visualization
processors.

The Lua configurations used with `AssetsWriter` are documented under
`configuration_files/assets_writer_*.lua`.
