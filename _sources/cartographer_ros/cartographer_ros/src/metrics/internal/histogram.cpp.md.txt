# src/metrics/internal/histogram.cpp

`histogram.cpp` implements the `Histogram` class declared in
`include/cartographer_ros/metrics/internal/histogram.h`.

## Observe

`Observe(value)`:

1. Acquires the mutex.
2. Finds the bucket whose upper boundary is the smallest one greater than
   `value` (the boundaries include `kInfiniteBoundary` as the last entry, so
   every value falls into some bucket).
3. Increments the corresponding `bucket_counts_` entry and adds `value` to
   `sum_`.

## Accessors

- `CountsByBucket()` — returns a map from each bucket boundary to its
  accumulated count (acquiring the mutex for a consistent snapshot).
- `Sum()` — returns the running sum of observed values.
- `CumulativeCount()` — returns the total number of observations.

## ToRosMessage

`ToRosMessage()` builds a `cartographer_ros_msgs::Metric` of type
`TYPE_HISTOGRAM` containing:

- The metric's labels.
- The `bucket_boundaries` array.
- The per-bucket `counts`.
- The `sum` and `cumulative_count`.

## Thread Safety

All state is guarded by the `absl::Mutex`; `Observe` and the accessors
lock it so observations from SLAM threads and reads from the metrics service
cannot race.
