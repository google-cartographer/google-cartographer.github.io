# configuration_files/assets_writer_ros_map.lua

`assets_writer_ros_map.lua` defines a minimal assets-writer pipeline that
produces only a ROS map from a finished pose graph.

## Purpose

This configuration writes a 2D occupancy grid as a loadable ROS map
(`.pgm` + `.yaml`) using `RosMapWritingPointsProcessor`. It is the 
map-only variant of the assets pipeline, useful when only a cost map is
needed from a pose graph.

## Pipeline

The `pipeline` section contains a single `write_ros_map` action. The
processor reads the `occupancy_grid` options (resolution, map frame,
tracking frame) from the config and writes the final map on `Flush`.

## Usage

Run with:

```sh
ros2 launch cartographer_ros assets_writer_ros_map.launch.py \
  bag_filenames:=/path/to.bag \
  pose_graph_filename:=/path/to.pbstream
```

This writes `<stem>.pgm` and `<stem>.yaml` in the current directory. The
resulting map can be loaded by a ROS map server for navigation.
