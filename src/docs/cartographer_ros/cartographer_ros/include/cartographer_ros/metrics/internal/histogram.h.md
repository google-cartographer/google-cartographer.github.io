# metrics/internal/histogram.h

`histogram.h` declares the `Histogram` class, the ROS wrapper for
Cartographer's `cartographer::metrics::Histogram`. It is implemented in
`src/metrics/internal/histogram.cpp`.

## Purpose

A histogram records observations into a set of configurable buckets and is
useful for tracking distributions (e.g. timing distributions inside the SLAM
pipeline). This wrapper implements Cartographer's `Histogram` interface and
serializes the bucket counts to a
`cartographer_ros_msgs::msg::Metric` message of type `TYPE_HISTOGRAM`.

## Constants and Types

- `kInfiniteBoundary` — the positive-infinity boundary used for the last
  (open-ended) bucket.
- `BucketBoundaries` — an alias for Cartographer's histogram bucket-boundary
  type.

## API

- **Constructor**: `Histogram(labels, bucket_boundaries)` — stores the label map and bucket boundaries and zero-initializes the bucket counts.
- **`Observe(value)`** — records an observation, incrementing the appropriate bucket (with `kInfiniteBoundary` capping the last bucket).
- **`CountsByBucket()`** — returns the count per bucket boundary.
- **`Sum()`** — returns the sum of all observed values.
- **`CumulativeCount()`** — returns the total number of observations.
- **`ToRosMessage()`** — returns a `Metric` message of type `TYPE_HISTOGRAM` with the labels, bucket boundaries, counts, sum, and cumulative count.

## Thread Safety

The bucket counts and sum are guarded by an `absl::Mutex`; `Observe` acquires
it for each observation.
