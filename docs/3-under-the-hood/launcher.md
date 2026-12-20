# What the launcher does

[← README](../../README.md) · Level 3 · the full detail

Everything starts from one script,
[`run_px4.sh`](../../src/px4_sitl_bringup/scripts/run_px4.sh). It starts each
program, checks that it is running, and shuts them all down in a safe order.

## Three ways to start

![The three modes and what each one starts](../diagrams/13-three-modes.svg)

```bash
./src/px4_sitl_bringup/scripts/run_px4.sh slam
```

There is a ROS 2 launch file that does the same thing by calling the script:

```bash
source /opt/ros/lyrical/setup.bash
source install/setup.bash
ros2 launch px4_sitl_bringup px4.launch.py mode:=slam
```

Add `--show-args` to that command to list its options without starting anything.

## Start and stop order

![The order programs start and stop in](../diagrams/14-start-and-stop-order.svg)

In the other two modes, the launcher also starts `x500_tf_bridge`, which
reports the drone's true position from Gazebo. It starts just after the bridge,
and stops just before it.

The launcher refuses to start if KISS-ICP or RTAB-Map is still running from an
earlier session, because old data would mix with the new map.

## Options

Put these in front of the command. They affect that one run only.

| Option | Effect |
| --- | --- |
| `HEADLESS=1` | No windows |
| `START_RVIZ=0` | Do not open RViz |
| `START_QGC=0` | Do not open QGroundControl |
| `PX4_GZ_WORLD=default` | Use PX4's empty world instead of our room |
| `RTABMAP_DATABASE_PATH=/path/to/name.db` | Choose the map's file name |

For example:

```bash
HEADLESS=1 ./src/px4_sitl_bringup/scripts/run_px4.sh slam
```

The script has more options near the top, such as where PX4 is stored.

## Logs

| Program | Log file |
| --- | --- |
| KISS-ICP | `/tmp/px4-kiss-icp.log` |
| RTAB-Map | `/tmp/px4-rtabmap.log` |
| RViz | `/tmp/px4-lidar-rviz.log` |
| QGroundControl | `/tmp/px4-qgroundcontrol.log` |
| PX4 | Printed in the terminal you started it from |

## Files in the package

All inside [`src/px4_sitl_bringup`](../../src/px4_sitl_bringup):

| File | Purpose |
| --- | --- |
| `scripts/run_px4.sh` | The launcher |
| `launch/px4.launch.py` | The ROS 2 way to start it |
| `config/lidar_bridge.yaml` | What the bridge passes on |
| `config/rtabmap.yaml` | Map settings |
| `models/x500/model.sdf` | The drone with our laser on it |
| `worlds/mapping_test.sdf` | The room |
| `rviz/x500_slam.rviz` | The RViz layout for `slam` |
| `rviz/x500_lidar.rviz` | The RViz layout for the other modes |
| `src/x500_tf_bridge.cpp` | Reports the true position from Gazebo |

If you add or rename a file here, rebuild the package:

```bash
source /opt/ros/lyrical/setup.bash
colcon build --packages-select px4_sitl_bringup --symlink-install
```
