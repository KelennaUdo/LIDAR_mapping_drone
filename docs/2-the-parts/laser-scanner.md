# Laser scanner

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** a spinning laser on top of the drone measures the distance
to everything around it, ten times a second.

![The laser mounted on the X500 drone](../images/x500_lidar_mount.png)

## What one scan looks like

Each dot is a place where the laser hit something. Together the dots are called
a **point cloud**.

![One raw scan shown in RViz](../images/raw_point_cloud.png)

## How a scan reaches the other programs

![The path from the laser to the programs that use it](../diagrams/08-from-laser-to-screen.svg)

Gazebo and ROS 2 use different message formats. The **bridge** translates
between them. It also passes on Gazebo's clock, so every program agrees on what
time it is inside the simulation.

## The settings

| Setting | Value | What it means |
| --- | --- | --- |
| Around | 360 degrees, 360 points | It sees in every direction |
| Up and down | 30 degrees, 16 rows | It does not see far above or below itself |
| Range | 0.3 m to 30 m | Closer or further than this is ignored |
| Speed | 10 scans a second | |
| Noise | 0.01 m | Small errors, like a real sensor |

These numbers are kept modest on purpose, so the laptop can keep up. They are
set in [`model.sdf`](../../src/px4_sitl_bringup/models/x500/model.sdf).

## Try it

With the simulator running, open a second terminal and check that scans are
arriving:

```bash
source /opt/ros/lyrical/setup.bash
ros2 topic hz /x500/lidar/points
```

You should see a rate close to 10.

**Next part:** [Motion tracking](motion-tracking.md)
