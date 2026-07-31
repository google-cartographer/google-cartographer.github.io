# launch/assets_writer_backpack_3d.launch.py

`assets_writer_backpack_3d.launch.py` runs the assets writer on a finished 3D
backpack pose graph.

## Launch Arguments

- `configuration_directory` — default the installed `configuration_files`.
- `config_file` — default `assets_writer_backpack_3d.lua`.
- `urdf_filename` — default `urdf/backpack_3d.urdf`.
- `bag_filenames` — the bag file(s) to replay (required).
- `pose_graph_filename` — the `.pbstream` pose graph to post-process
  (required).

## Nodes

- **`cartographer_assets_writer`** — started with
  `-configuration_directory`, `-configuration_basename` (from `config_file`),
  `-urdf_filename`, `-bag_filenames`, and `-pose_graph_filename`, with
  `use_sim_time: false`.

## Usage

```sh
ros2 launch cartographer_ros assets_writer_backpack_3d.launch.py \
  bag_filenames:=/path/to/backpack_3d.bag \
  pose_graph_filename:=/path/to/backpack_3d.pbstream
```

This produces the 3D assets declared by `assets_writer_backpack_3d.lua`
(XYZ and PLY point clouds) in the current directory.
