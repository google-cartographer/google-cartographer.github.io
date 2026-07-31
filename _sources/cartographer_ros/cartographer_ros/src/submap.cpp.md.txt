# src/submap.cpp

`submap.cpp` implements the submap conversion helpers declared in
`include/cartographer_ros/submap.h`.

## CreateSubmapTexture

`CreateSubmapTexture(submap_id, submap, cell_size, max_resolution, texture)`:

1. For a `Submap2D`, extracts the submap's probability grid and, using the
   `resolution` metadata, produces the occupancy data.
2. Builds the texture's dimensions: `width * cell_size` / `height *
   cell_size` pixels, downsampling the source grid to the requested cell
   size (clamped to `max_resolution`).
3. Encodes each cell as a `SubmapTexture::SubmapTexture::kOccupied` /
   `kFree` / `kUnknown` value (2 = occupied, 0 = free, 1 = unknown).
4. Fills the texture's `origin` (from the submap's local pose converted via
   `ToGeometryMsgPose`) and `resolution` fields.

For a `Submap3D`, the same logic applies using the high-resolution 3D range
data projected onto the grid.

## CreateSubmapList

`CreateSubmapList(...)`:

- Iterates over the map builder's submaps (per trajectory), converting each
  to a `cartographer_ros_msgs::SubmapEntry` with:
  - `submap_version` — the submap's version counter.
  - `submap_pose` — the submap's global pose from the pose graph, expressed
    in the map frame.
- Returns the assembled `SubmapList` message that the node publishes.

## Usage

`MapBuilderBridge::GetSubmapList` and `GetSubmap` (in `map_builder_bridge.cpp`)
delegate to these functions when serving the periodic submap-list publication
and submap texture requests.
