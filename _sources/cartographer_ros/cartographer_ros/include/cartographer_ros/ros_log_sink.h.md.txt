# ros_log_sink.h

`ros_log_sink.h` declares the `RosLogSink` class, which routes Google glog
log output into ROS 2 logging. It is implemented in `src/ros_log_sink.cpp`.

## Purpose

Cartographer and this package use Google's glog for logging. On a ROS 2
system, users expect log messages to appear via the standard ROS logging
(`/rosout`, console output). `RosLogSink` is a `google::LogSink` that
forwards each glog record to `RCLCPP` log macros so all logs end up in the
ROS logging system.

## Behavior

- The constructor installs the sink on the glog logging system and disables
  glog's own stderr output to avoid duplicate printing.
- `send(...)` is called by glog for every log record; the implementation maps
  the glog severity level (`INFO`, `WARNING`, `ERROR`, `FATAL`) onto the
  corresponding `rclcpp` severity and logs the message with the caller's
  source file and line.
- The destructor removes the sink from glog, restoring normal logging when
  the node shuts down.

## Usage

`RosLogSink` is instantiated at the start of the node executables (e.g.
`node_main.cpp`) so that all Cartographer logging during the node's lifetime
is captured by ROS logging.
