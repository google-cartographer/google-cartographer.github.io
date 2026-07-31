# cartographer/mapping/internal/2d/scan_matching/real_time_correlative_scan_matcher_2d.h

## Overview

`RealTimeCorrelativeScanMatcher2D` implements the exhaustive correlative scan matching algorithm from "Real-Time Correlative Scan Matching" (Olson). Unlike the branch-and-bound `FastCorrelativeScanMatcher2D`, it evaluates every candidate pose in the search space against the current grid and returns the best score. In local SLAM it optionally refines the pose prediction before the Ceres matcher runs.

## Class: `cartographer::mapping::scan_matching::RealTimeCorrelativeScanMatcher2D`

### Construction

```cpp
explicit RealTimeCorrelativeScanMatcher2D(
    const proto::RealTimeCorrelativeScanMatcherOptions& options);
```

### Match

```cpp
double Match(const transform::Rigid2d& initial_pose_estimate,
             const sensor::PointCloud& point_cloud, const Grid2D& grid,
             transform::Rigid2d* pose_estimate) const;
```

Returns the score of the best candidate and updates `pose_estimate` with the winning pose.

### ScoreCandidates

```cpp
void ScoreCandidates(const Grid2D& grid,
                     const std::vector<DiscreteScan2D>& discrete_scans,
                     const SearchParameters& search_parameters,
                     std::vector<Candidate2D>* candidates) const;
```

Scores every candidate against the grid and applies a smooth penalty for translation and rotation deltas. Visible for testing.

## Algorithm

1. The point cloud is rotated by the initial rotation and a `SearchParameters` object is built from `linear_search_window`, `angular_search_window`, and the grid resolution.
2. `GenerateRotatedScans` produces one rotated copy of the scan per angular perturbation.
3. `DiscretizeScans` converts each rotated scan into `DiscreteScan2D` cell indices.
4. `GenerateExhaustiveSearchCandidates` enumerates every `(scan_index, x_offset, y_offset)` combination inside the per-scan linear bounds.
5. `ScoreCandidates` computes the score of each candidate and applies a decay term:
   ```
   score *= exp(-( translation_delta_cost_weight * (x^2 + y^2)
                    + rotation_delta_cost_weight * |orientation| ))
   ```
6. The candidate with the maximum score becomes the result; its offsets are added to the initial pose estimate.

### Candidate Scoring

Scoring depends on the grid type:

- **ProbabilityGrid** — the mean of `GetProbability()` over all discretized scan points.
- **TSDF2D** — a TSD-weighted mean:
  ```
  normalized_tsd_score = (max_correspondence_cost - |tsd|) / max_correspondence_cost
  candidate_score     = sum(normalized_tsd_score * weight) / sum(weight)
  ```

## Options

`proto::RealTimeCorrelativeScanMatcherOptions`:

| Field | Type | Meaning |
|-------|------|---------|
| `linear_search_window` | double | Linear search window in meters |
| `angular_search_window` | double | Angular search window in radians |
| `translation_delta_cost_weight` | double | Penalty for translation offset from the initial pose |
| `rotation_delta_cost_weight` | double | Penalty for rotation offset from the initial pose |

## Configuration

From `trajectory_builder_2d.lua`:

```lua
real_time_correlative_scan_matcher = {
  linear_search_window = 0.15,
  angular_search_window = math.rad(20.),
  translation_delta_cost_weight = 1e-1,
  rotation_delta_cost_weight = 1e-1,
}
```

## Role in the SLAM Pipeline

When `use_online_correlative_scan_matching` is enabled, `LocalTrajectoryBuilder2D` calls this matcher with the pose prediction to produce the `initial_ceres_pose` for the Ceres matcher, which then refines it to sub-cell accuracy. The observed score is recorded as `mapping_2d_local_trajectory_builder_scores`.

## See Also

- [FastCorrelativeScanMatcher2D](fast_correlative_scan_matcher_2d.md) — Precomputed branch-and-bound variant
- [CeresScanMatcher2D](ceres_scan_matcher_2d.md) — Refinement stage after this matcher
- [LocalTrajectoryBuilder2D](../local_trajectory_builder_2d.md) — Online caller
