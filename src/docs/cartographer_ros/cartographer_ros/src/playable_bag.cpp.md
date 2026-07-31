# src/playable_bag.cpp

`playable_bag.cpp` implements the `PlayableBag` class declared in
`include/cartographer_ros/playable_bag.h`.

## Construction

The constructor opens the bag with a `rosbag2_cpp::Reader`, reads the storage
metadata to determine the bag's start and end times, and stores the topic
remapping map and the callback. The `bagfile_timestamp_offset_sec` is applied
to every message timestamp when `bagfile_translate_to_identity_transform` is
set, and the remapping map maps the topics the offline node expects onto the
actual topics stored in the bag.

## PlayUntil

`PlayUntil(until)` iterates over the bag's messages whose timestamp is
strictly before `until`:

1. Reads the next serialized message from the bag.
2. Deserializes the message payload with the message type's deserializer.
3. Applies the topic remapping (so the callback receives the configured
   topic name).
4. Calls the stored callback with the topic, message type, serialized data,
   and the message's `rclcpp::Time` stamp (shifted by the offset if
   configured).

The method returns the number of messages delivered. When the bag is
exhausted, `PlayUntil` returns without delivering anything further.

## PeekNextTime / GetEndTime

- `PeekNextTime()` returns the timestamp of the next message (the bag's end
  time if exhausted) without consuming it.
- `GetEndTime()` returns the bag's end time from the storage metadata.

## Usage

The offline node calls `PlayUntil` in a loop, advancing simulated time by a
small increment between calls, which effectively replays the bag at the
recorded rate.
