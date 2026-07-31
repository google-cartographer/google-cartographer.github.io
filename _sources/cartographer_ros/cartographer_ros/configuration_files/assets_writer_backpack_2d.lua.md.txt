# configuration_files/assets_writer_backpack_2d.lua

`assets_writer_backpack_2d.lua` defines the post-processing pipeline that
converts a finished 2D backpack mapping run into output assets.

## Purpose

When run by `cartographer_assets_writer`, this configuration takes the
`.pbstream` pose graph of a 2D backpack run and produces the standard
Cartographer demo assets: a colored 2D point cloud reconstruction and the
corresponding ROS map.

## Pipeline

The file's `pipeline` section is a list of points-processor entries:

- A `write_xyz` action that writes the reconstructed 2D point cloud to an
  XYZ file.
- A `write_ply` action that writes the same cloud to a PLY file.
- A `write_ros_map` action that writes the 2D occupancy grid as a ROS map
  (`RosMapWritingPointsProcessor`, see
  `ros_map_writing_points_processor.h`).
- Optionally an `intensity_to_color` or coloring step that assigns colors to
  the output points.

The output filenames are derived from the bag and pose-graph stems.

## Usage

Run with:

```sh
ros2 launch cartographer_ros assets_writer_backpack_2d.launch.py \
  bag_filenames:=/path/to.bag \
  pose_graph_filename:=/path/to.pbstream
```

This produces the `.xyz`, `.ply`, and `.pgm`/`.yaml` outputs in the current
directory.
