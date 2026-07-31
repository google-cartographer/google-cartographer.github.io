# submap_display.h — SubmapsDisplay class

`include/cartographer_rviz/submaps_display.h` declares the RViz plugin class `SubmapsDisplay`, together with the helper type `Trajectory` that groups the submaps belonging to one trajectory.

## Trajectory

```cpp
struct Trajectory : public QObject { ... };
```

`Trajectory` is a `QObject` struct (Qt does not allow a private nested QObject class, hence it lives at namespace scope). It holds:

- `visibility` — a `BoolProperty` controlling whether the whole trajectory is shown.
- `pose_markers_visibility` — a `BoolProperty` toggling the pose markers of the trajectory's submaps.
- `submaps` — a `std::map<int, std::unique_ptr<DrawableSubmap>>` mapping submap index to drawable.

Its private slots `AllEnabledToggled()` and `PoseMarkersEnabledToggled()` propagate property changes to every submap in the trajectory.

## SubmapsDisplay

```cpp
class SubmapsDisplay
    : public ::rviz_common::MessageFilterDisplay<cartographer_ros_msgs::msg::SubmapList>,
      rclcpp::Node
```

The plugin derives from RViz's `MessageFilterDisplay<SubmapList>` (giving it a topic subscription) and additionally inherits `rclcpp::Node` directly so it can create the `SubmapQuery` service client. It is a `QObject` with a `Q_OBJECT` macro.

It visualizes a map represented by a collection of submaps. The "X-ray" view is produced by shipping per-submap textures that contain pre-multiplied alpha and grayscale values which are alpha-blended together.

### Public interface

- Default constructor and destructor; copy construction/assignment are deleted.

### Private slots

- `Reset()` — resets the display (e.g. when the service property changes).
- `AllEnabledToggled()` — toggles all trajectories at once.
- `PoseMarkersEnabledToggled()` — toggles all pose markers.
- `ResolutionToggled()` — toggles the high/low resolution slices of every submap.

### Private members and overrides

The RViz callback methods (`onInitialize`, `reset`, `processMessage`, `update`) are overridden. State and properties include:

- `tf_buffer_`, `tf_listener_` — TF2 buffer and listener for map/tracking-frame transforms.
- `callback_group_`, `callback_group_executor_` — a dedicated mutually-exclusive callback group and a `SingleThreadedExecutor` used for submap texture service calls.
- `client_` — the `SubmapQuery` service client.
- `submap_query_service_property_`, `tracking_frame_property_` — string properties for the service name and the tracking frame.
- `map_frame_` — the frame id from the `SubmapList` header.
- `map_node_` — an OGRE scene node representing the map frame.
- `trajectories_` — `std::map<int, std::unique_ptr<Trajectory>>`, guarded by `mutex_`.
- `slice_high_resolution_enabled_`, `slice_low_resolution_enabled_` — bool properties for the two slices.
- `trajectories_category_`, `visibility_all_enabled_`, `pose_markers_all_enabled_` — the "Submaps" property tree and its global toggles.
- `fade_out_start_distance_in_meters_` — the z-distance at which submap fading begins.

A `CreateClient()` helper creates (or re-creates) the service client.
