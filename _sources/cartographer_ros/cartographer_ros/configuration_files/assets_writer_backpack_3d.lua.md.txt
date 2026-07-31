# configuration_files/assets_writer_backpack_3d.lua

`assets_writer_backpack_3d.lua` defines the post-processing pipeline for a
finished 3D backpack mapping run.

## Purpose

This configuration turns the `.pbstream` pose graph of a 3D backpack run into
a colored 3D reconstruction. The 3D pipeline accumulates the full 3D range
data into a dense point cloud and writes it out.

## Pipeline

The `pipeline` section contains:

- A `write_xyz` action writing the reconstructed 3D point cloud to an XYZ
  file.
- A `write_ply` action writing the same cloud to a PLY file with colors.
- Coloring steps that map point intensity/reflectivity to RGB colors for the
  output.

Because the 3D map produces a large point cloud, the output files are
typically much larger than the 2D pipeline's.

## Usage

Run with:

```sh
ros2 launch cartographer_ros assets_writer_backpack_3d.launch.py \
  bag_filenames:=/path/to.bag \
  pose_graph_filename:=/path/to.pbstream
```

This produces the `.xyz` and `.ply` outputs (and optionally a ROS map) in the
current directory.
