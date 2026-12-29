---
title: Assets writer
parent: Maps and localization
nav_order: 3
---

# Assets writer
{: .no_toc }

`cartographer_assets_writer` replays the range data from a bag along the optimized trajectory in a `.pbstream`. It can write point clouds, X-ray images and maps from it. Because it goes back to the raw data, the results are sharper than anything built from submaps.

1. TOC
{:toc}

## Run it

You need the original bag, and the `.pbstream` made from it. A Lua file defines what to produce.

```bash
ros2 run cartographer_ros cartographer_assets_writer \
  -configuration_directory $(ros2 pkg prefix --share cartographer_ros)/configuration_files \
  -configuration_basename assets_writer_ros_map.lua \
  -bag_filenames ~/bags/my_bag \
  -pose_graph_filename ~/maps/my_map.pbstream \
  -urdf_filename ~/my_robot/robot.urdf \
  -output_file_prefix ~/maps/my_map_
```

See [Command-line tools](cli-tools.md#cartographer_assets_writer) for every flag. Three ported launch files wrap this command: `assets_writer_backpack_2d.launch.py`, `assets_writer_backpack_3d.launch.py` and `assets_writer_ros_map.launch.py`.

Points to know:

- Give **one bag per trajectory**, in the same order as the trajectories in the `.pbstream`. The tool aborts if the numbers differ.
- It processes *every* laser scan and point cloud topic in the bag, whether or not SLAM used it.
- Without `-urdf_filename`, the sensor transforms must be in the bag's `/tf` or `/tf_static`. A missing transform ends the program.
- `-output_file_prefix` is simply put in front of each file name, so end it with `/` or `_`. By default it is the first bag's name plus `_`.
- The last second of the bag is not processed.

## Write a pipeline

The configuration has two keys. `tracking_frame` must match the one used for SLAM. `pipeline` is a list of stages, and points flow through them in order:

```lua
include "transform.lua"

options = {
  tracking_frame = "base_link",
  pipeline = {
    { action = "min_max_range_filter", min_range = 0.5, max_range = 30. },
    { action = "voxel_filter_and_remove_moving_objects", voxel_size = 0.05 },
    { action = "dump_num_points" },
    { action = "write_ply", filename = "points.ply" },
    {
      action = "write_xray_image",
      voxel_size = 0.03,
      filename = "xray_top",
      transform = XY_TRANSFORM,
    },
  },
}

return options
```

A stage affects everything after it, so filters go first and writers go after them. You can use the same action more than once.

### Filters

| Action | Keys | Effect |
|:--|:--|:--|
| `min_max_range_filter` | `min_range`, `max_range` | Keep points between these distances from the sensor. |
| `vertical_range_filter` | `min_z`, `max_z` | Keep points whose height relative to the sensor lies in this range. |
| `voxel_filter_and_remove_moving_objects` | `voxel_size`, `miss_per_hit_limit` (optional, `3`) | Remove points in voxels that rays pass through more than this many times per hit. Reads the bag three times, so it must come **before** any `write_xray_image`, `write_probability_grid` or `write_ros_map` stage. |
| `fixed_ratio_sampler` | `sampling_ratio` | Keep this fraction of the points. |
| `frame_id_filter` | `keep_frames` *or* `drop_frames` (lists) | Keep or drop points from certain sensor frames. |

### Colors

| Action | Keys | Effect |
|:--|:--|:--|
| `intensity_to_color` | `min_intensity`, `max_intensity`, `frame_id` (optional) | Color points gray by intensity. |
| `color_points` | `frame_id`, `color` (`{r, g, b}`, 0–255) | Give all points of one sensor frame a fixed color. |

### Writers

| Action | Keys | Output |
|:--|:--|:--|
| `write_ros_map` | `filestem`, `resolution`, `range_data_inserter` | A `.pgm` and `.yaml` map. |
| `write_ply` | `filename` | A PLY point cloud. |
| `write_pcd` | `filename` | A PCD point cloud. |
| `write_xyz` | `filename` | Plain text, one `x y z` per line. |
| `write_xray_image` | `filename` (no extension), `voxel_size`, `transform`, `saturation_factor` (optional, `1`), `draw_trajectories` (optional, `true`), `separate_floors` (optional, `false`) | A PNG looking through the building. With `separate_floors` it writes one image per detected floor, and needs a single trajectory. |
| `write_probability_grid` | `filename` (no extension), `resolution`, `range_data_inserter`, `draw_trajectories` (optional, `true`), `output_type` (optional, `"png"` or `"pb"`) | An occupancy image, or a serialized grid. |
| `write_hybrid_grid` | `filename`, `voxel_size`, `range_data_inserter` | A serialized 3D grid. |
| `dump_num_points` | none | Logs the number of points that reached this stage. |

`range_data_inserter` is a table. For `write_ros_map` and `write_probability_grid` it takes `hit_probability`, `miss_probability` and optionally `insert_free_space`, as in the [2D options](config-2d.md#probability-grid-inserter). For `write_hybrid_grid` it takes the four keys of the [3D inserter](config-3d.md#submaps).

`transform` turns the points before projecting them. `transform.lua` provides `XY_TRANSFORM` (top view), `XZ_TRANSFORM` and `YZ_TRANSFORM` (side views). To define your own, use `{ translation = {x, y, z}, rotation = {roll, pitch, yaw} }`.

{: .note }
> X-ray images of large buildings use a lot of memory. A comment in `assets_writer_backpack_2d.lua` estimates about 25 GiB for the Deutsches Museum bag with that file. Write fewer images or raise `voxel_size` to reduce it.

*Source: `src/assets_writer.cpp`, `src/assets_writer_main.cpp`, `src/ros_map_writing_points_processor.cpp`, and the core library's `io/points_processor_pipeline_builder.cc` and `io/*_points_processor.cc`.*
