# src/assets_writer_main.cpp

`assets_writer_main.cpp` is the entry point for the
`cartographer_assets_writer` executable, which post-processes a finished pose
graph into assets.

## Flags

The executable parses these gflags:

- `-configuration_directory` — directory containing the Lua pipeline
  configuration.
- `-configuration_basename` — the Lua file describing the pipeline.
- `-urdf_filename` — the URDF robot model (used for fixed-frame transforms).
- `-bag_filenames` — comma-separated list of bag files to replay.
- `-pose_graph_filename` — the `.pbstream` pose graph to post-process.

## Startup Sequence

1. Parse the flags and install the `RosLogSink`.
2. Check the Cartographer protobuf version.
3. Construct an `AssetsWriter` with the bag files, the pose graph filename,
   and the URDF filename.
4. Call `Run(configuration_directory, configuration_basename)`, which loads
   the pose graph, builds the points-processor pipeline, replays the bags,
   and writes the output assets.

## Output

The assets writer produces the files declared by the pipeline configuration
(e.g. `.ply`/`.xyz` point clouds and `.pgm`/`.yaml` ROS maps). The output
file stems derive from the bag and pose-graph names, as described in
`assets_writer.cpp`.

The `assets_writer_*.launch.py` launch files wrap this executable with the
appropriate default arguments (see `launch/`).
