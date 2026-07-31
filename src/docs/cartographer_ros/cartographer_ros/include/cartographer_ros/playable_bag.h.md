# playable_bag.h

`playable_bag.h` declares the `PlayableBag` class, which reads a ROS 2 bag
file and replays its messages at the correct rate. It is implemented in
`src/playable_bag.cpp`.

## Purpose

The offline node needs to feed recorded sensor data into Cartographer as if
it were arriving live. `PlayableBag` wraps a `rosbag2_cpp::Reader` and yields
the bag's messages one at a time, delivering each message to a callback and
pausing (sleeping) so that messages are processed in their original time
order relative to simulated time.

## Key API

The header declares:

- **Constructor**: `PlayableBag(const std::string& bag_filename, const int bagfile_timestamp_offset_sec, const bool bagfile_translate_to_identity_transform, const std::unordered_map<std::string, std::string>& additional_topics_to_remap, const common::Time& start_time, const common::Time& end_time, const std::function<void(const std::string& topic, const std::string& type, const std::string& serialized_data, const rclcpp::Time&)>& callback)`.
- **`PlayUntil(const common::Time& until) const`** — replays messages whose timestamp falls before the given time, calling the callback for each.
- **`PeekNextTime() const`** — returns the timestamp of the next message without consuming it.
- **`GetEndTime() const`** — returns the time at which the bag ends.

## Behavior

- The bag is opened with `rosbag2_cpp::Reader` and its storage metadata is
  used to determine the time range of the recording.
- Topic remapping (configured via `additional_topics_to_remap`) is applied so
  that a bag recorded under one topic name can be delivered on another.
- `PlayUntil` iterates over the bag's serialized messages, deserializes each
  `sensor_msgs` message, and invokes the callback with the topic, message
  type, serialized data, and timestamp. It respects the configured timestamp
  offset for bags whose clocks are shifted.
- Message delivery is ordered by time, and the offline node calls `PlayUntil`
  repeatedly as it simulates the passage of time.

The `OfflineNode` uses `PlayableBag` to feed each configured sensor topic
into the `Node`'s handlers, making offline reconstruction of a pose graph
straightforward.
