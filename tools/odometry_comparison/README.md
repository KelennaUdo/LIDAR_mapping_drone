# KISS-ICP and PX4 Odometry Comparison

[← README](../../README.md) · [Motion tracking](../../docs/2-the-parts/3-motion-tracking.md)

This developer tool compares the position trajectory estimated by KISS-ICP
with the position trajectory estimated by PX4. It does not command the drone,
change either estimator, or tune KISS-ICP.

## How It Works

![Two separate estimates of one flight are compared](../../docs/diagrams/19-checking-the-tracker.svg)

PX4 normally reports positions in North-East-Down (NED). The tool converts
them to East-North-Up (ENU), moves both trajectories to a common starting
origin, and rotates the KISS-ICP XY trajectory to match PX4 without changing
its scale.

## Run The Comparison

Connect the external PX4 workspace first:

```bash
cd /home/kelenna-udo/LIDAR_mapping_drone
./scripts/px4_workspace.sh connect
```

In terminal 1, start the comparison collector:

```bash
cd /home/kelenna-udo/LIDAR_mapping_drone
./tools/odometry_comparison/run_comparison.sh
```

In terminal 2, launch KISS-ICP and replay a recorded flight. Replace
`YOUR_RECORDING` with a folder inside `bags/`. Recordings are not stored in Git,
so you may need to [record a flight](../../docs/reference/commands.md#ros-2)
first.

```bash
source /opt/ros/lyrical/setup.bash
source /mnt/px4-workspace/px4_ros2_ws/install/setup.bash
source /mnt/px4-workspace/kiss_icp_ws/install/setup.bash

ros2 launch kiss_icp odometry.launch.py \
  topic:=/x500/lidar/points \
  bagfile:=/home/kelenna-udo/LIDAR_mapping_drone/bags/YOUR_RECORDING \
  visualize:=true
```

After playback finishes, return to terminal 1 and press `Ctrl+C`. The collector
will save its results and print the output directory.

## Generated Results

Each test creates a timestamped directory under `generated/` containing:

```text
trajectory_xy.png
position_vs_time.png
position_error.png
trajectory_data.csv
summary.txt
```

Generated results are ignored by Git.

## Limitations

- PX4 odometry is another estimate, not simulation ground truth.
- This first tool compares position only, not attitude or velocity.
- KISS-ICP estimates the LiDAR pose while PX4 estimates the vehicle body pose.
- Samples are synchronized using shared receipt timing during bag playback.
- Horizontal alignment removes the arbitrary starting-heading difference but
  does not change trajectory scale.
