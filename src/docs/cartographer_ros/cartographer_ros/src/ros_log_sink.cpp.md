# src/ros_log_sink.cpp

`ros_log_sink.cpp` implements the `RosLogSink` class declared in
`include/cartographer_ros/ros_log_sink.h`.

## Construction

The constructor:

1. Calls `google::InitGoogleLogging` to initialize glog.
2. Adds `this` as a glog sink via `google::AddLogSink`.
3. Sets `FLAGS_stderrthreshold` and disables glog's own logging to stderr so
   that output is not printed twice (once by glog, once by ROS).

## send

The glog `LogMessage::send(...)` override receives every log record:

- Maps the glog severity to the matching `rclcpp` log level:
  - `INFO` → `RCLCPP_INFO`
  - `WARNING` → `RCLCPP_WARN`
  - `ERROR` → `RCLCPP_ERROR`
  - `FATAL` → `RCLCPP_FATAL`
- Extracts the log line, file, and line number from the `LogMessage`.
- Emits the message through ROS logging so it appears in `/rosout` and the
  console with the standard ROS formatting.

## Destruction

The destructor removes the sink with `google::RemoveLogSink`, restoring
glog's default behavior when the node shuts down.

## Usage

Instantiating `RosLogSink` early in `node_main.cpp`, `offline_node_main.cpp`,
and the other executables ensures all Cartographer glog output is captured by
ROS logging for the lifetime of the node.
