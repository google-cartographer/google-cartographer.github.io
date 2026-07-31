# submap.h

`submap.h` declares the helpers that extract a `cartographer_ros_msgs::SubmapTexture`
from a Cartographer submap and that build the metadata for submap list
messages. It is implemented in `src/submap.cpp`.

## Purpose

The node publishes the current set of submaps so clients (like RViz) can
visualize the map being built. `submap.h` provides the conversion functions
that turn Cartographer's `Submap` objects (with their `Submap2D`/`Submap3D`
data and range data) into the ROS message types the node publishes.

## Key API

The header declares:

- **`CreateSubmapTexture(const cartographer::mapping::SubmapId& submap_id, const cartographer::mapping::Submap* submap, int cell_size, int max_resolution, cartographer_ros_msgs::msg::SubmapTexture* const texture)`** — extracts the occupancy data of a submap into a `SubmapTexture` message, downsampling to the requested cell size and max resolution and encoding the pixels and the texture's origin and dimensions.
- **`CreateSubmapList(...)`** — builds a `cartographer_ros_msgs::msg::SubmapList` containing the current submaps of all trajectories, along with their poses.
- **`FromProto(const cartographer::mapping::proto::SubmapList::SubmapEntry&, cartographer_ros_msgs::msg::SubmapEntry* )`** and **`ToGeometryMsgPose`** — helpers to convert a submap's pose from the Cartographer proto form to the ROS message form.

## Usage

`MapBuilderBridge::GetSubmapList` and `GetSubmap` (see `map_builder_bridge.h`)
call these helpers when building the `SubmapList` message that the node
publishes periodically on the submap-list topic.

## Cross-References

- [Submaps (cartographer)](../../../../cartographer/mapping/submaps.md) — Core submap hierarchy (Submap2D, Submap3D)
- [Submap2D (cartographer)](../../../../cartographer/mapping/2d/submap_2d.md) — 2D submap with ProbabilityGrid
- [Submap3D (cartographer)](../../../../cartographer/mapping/3d/submap_3d.md) — 3D submap with HybridGrid
- [SubmapTexture (cartographer_ros_msgs)](../../../cartographer_ros_msgs/msg/SubmapTexture.md) — ROS message definition
- [SubmapList (cartographer_ros_msgs)](../../../cartographer_ros_msgs/msg/SubmapList.md) — ROS message definition
- [SubmapsDisplay (cartographer_rviz)](../../../cartographer_rviz/include/cartographer_rviz/submaps_display.h.md) — RViz plugin that consumes SubmapList
