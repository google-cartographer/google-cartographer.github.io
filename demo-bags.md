---
title: Demo recordings
nav_order: 12
---

# Demo recordings
{: .no_toc }

1. TOC
{:toc}

## Convert a ROS 1 bag

`ros2 bag` cannot read ROS 1 `.bag` files. Convert them with [`rosbags-convert`](https://ternaris.gitlab.io/rosbags/topics/convert.html), which needs Python 3.10 or newer but no ROS installation:

```bash
pipx install rosbags
rosbags-convert --src recording.bag --dst recording
```

`--dst` is the name of a new **directory**. It must not exist yet.

| ROS 2 distro | Extra option | Why |
|:--|:--|:--|
| Jazzy, Lyrical, Rolling | none | They read the default format, version 9. |
| Humble | `--dst-version 8` | Humble rejects version 9 with `Exception on parsing info file: yaml-cpp: error … bad conversion`. |

Other useful options are `--dst-storage mcap`, and `--exclude-topic` or `--include-topic` to leave out data you don't need.

- Standard messages are converted correctly, including the removal of the `seq` field that ROS 1 headers have.
- `cartographer_ros_msgs/LandmarkList` is converted too, because the bag contains its definition and the fields are the same in ROS 2.
- Frame names that start with `/` are **not** changed, and Cartographer aborts on them. See [Troubleshooting](troubleshooting.md#frame-names-with-a-leading-slash).

{: .note }
> **How this was verified:** with rosbags 0.11.11, simulated ROS 1 bags containing `Imu`, `MultiEchoLaserScan` and `LandmarkList` messages were converted and read back. The laser and IMU bag produced a correct map on Jazzy (default format) and on Humble (version 8). The public bags below could not be downloaded in the test environment. Lyrical and Rolling were not tested.

## Launch files and bags

All bags are under `https://storage.googleapis.com/cartographer-public-data/bags/`. Convert each before use.

| Demo | Bag | Size | Launch file |
|:--|:--|:--|:--|
| 2D backpack | `backpack_2d/b2-2016-04-05-14-44-52.bag` | 94 MB | `demo_backpack_2d.launch.py` |
| 2D backpack, long | `backpack_2d/cartographer_paper_deutsches_museum.bag` | | `demo_backpack_2d.launch.py` |
| 3D backpack | `backpack_3d/with_intensities/b3-2016-04-05-14-14-00.bag` | 9.1 GB | `demo_backpack_3d.launch.py` |
| Low-cost laser | `revo_lds/cartographer_paper_revo_lds.bag` | | `demo_revo_lds.launch.py` |
| Tracked robot, 3D | `taurob_tracker/taurob_tracker_simulation.bag` | | `demo_taurob_tracker.launch.py` |
| Landmarks | `mir/landmarks_demo_uncalibrated.bag` | 42 MB | `offline_mir_100_rviz.launch.py` |

The online demos take the bag as `bag_filename:=`:

```bash
ros2 launch cartographer_ros demo_revo_lds.launch.py bag_filename:=$HOME/bags/revo
```

A full list of recordings, with their known problems, is in the original [`data.rst`](https://github.com/ros2/cartographer_ros/blob/ros2/docs/source/data.rst). See [Launch files](launch-files.md) for all arguments.

### Landmark demo

{: .bug }
> `offline_mir_100_rviz.launch.py` passes `-use_bag_transforms false` and `-keep_running False` as separate words. The flag parser reads both as **true**, whatever you set. So the demo uses the bag's transforms as well as the URDF, and never exits by itself. See [Boolean flags](ros-api.md#command-line-flags).

### Localization demo

Make a map from one recording, then localize another recording in it:

```bash
cd ~/bags
wget https://storage.googleapis.com/cartographer-public-data/bags/backpack_2d/b2-2016-04-27-12-31-41.bag
rosbags-convert --src b2-2016-04-27-12-31-41.bag --dst museum2     # Humble: add --dst-version 8

# "museum" is the recording from the quick start. Writes museum.pbstream.
# no_rviz:=true keeps running after it finishes, so stop it with Ctrl-C.
ros2 launch cartographer_ros offline_backpack_2d.launch.py bag_filenames:=$HOME/bags/museum no_rviz:=true

ros2 launch cartographer_ros demo_backpack_2d_localization.launch.py \
  load_state_filename:=$HOME/bags/museum.pbstream \
  bag_filename:=$HOME/bags/museum2
```

The 3D version uses `offline_backpack_3d.launch.py` and `demo_backpack_3d_localization.launch.py`, with `backpack_3d/b3-2016-04-05-13-54-42.bag` (6.1 GB) and `backpack_3d/b3-2016-04-05-15-52-20.bag` (2.7 GB).
