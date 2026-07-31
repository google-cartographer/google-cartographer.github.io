# src/tf_bridge.cpp

`tf_bridge.cpp` implements the `TfBridge` class declared in
`include/cartographer_ros/tf_bridge.h`.

## LookupToTracking

`LookupToTracking(from_frame, time)`:

1. Calls `tf_buffer_->lookupTransform` with the tracking frame as the target
   and `from_frame` as the source.
2. If the lookup succeeds, converts the resulting `geometry_msgs/TransformStamped`
   into a `cartographer::transform::Rigid3d` using `ToRigid3d`.
3. If the lookup fails (timeout or missing frame), logs an error and returns
   an identity `Rigid3d`, and records that the transform is missing.

The timeout used for the lookup is the configured
`lookup_transform_timeout_sec`.

## TransformToPose

`TransformToPose(transform, from_frame, time)` converts a `Rigid3d` (in
`from_frame`) to a `geometry_msgs/PoseStamped` expressed in the tracking
frame at the given time. It:

1. Looks up the `from_frame` → tracking-frame transform.
2. Multiplies `transform` by the lookup result.
3. Converts the result to a pose message with `ToGeometryMsgPose` and stamps
   it with the message time.

This is used when publishing the tracked pose and when converting landmark
observations to the tracking frame.

## Missing-Transform Handling

When `ignore_tf_to_optimize_pose` is set in the constructor, the bridge
returns identity transforms and does not log errors for failed lookups. This
mode is used when replaying bags without a live TF tree (e.g. in the offline
node and the assets writer), where transforms are assumed to be handled by
the URDF-seeded buffer or not needed.
