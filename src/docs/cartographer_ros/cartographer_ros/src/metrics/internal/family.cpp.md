# src/metrics/internal/family.cpp

`family.cpp` implements the family wrapper classes declared in
`include/cartographer_ros/metrics/internal/family.h`.

## CounterFamily

- **`Add(labels)`** — creates a new `Counter` wrapper (from
  `metrics/internal/counter.h`) with the given labels, stores it in the
  family's `wrappers_` vector, and returns it. The label set is used to
  identify the metric instance within the family.
- **`ToRosMessage()`** — builds a `cartographer_ros_msgs::MetricFamily`
  message containing the family `name` and `description`, then appends one
  `Metric` per wrapper by calling each wrapper's `ToRosMessage()`.

## GaugeFamily

Mirrors `CounterFamily`, but with `Gauge` wrappers (from
`metrics/internal/gauge.h`).

## HistogramFamily

- The constructor stores the bucket `boundaries_` for later serialization.
- **`Add(labels)`** — creates a `Histogram` wrapper with the labels and the
  family's boundaries.
- **`ToRosMessage()`** — builds the `MetricFamily` message, appending each
  histogram's `Metric` (type `TYPE_HISTOGRAM`) which carries the bucket
  boundaries, counts, sum, and cumulative count.

## Usage

These classes are the ROS view of Cartographer's metric families. The
`FamilyFactory` (see `metrics/family_factory.cpp`) owns and serializes them.
