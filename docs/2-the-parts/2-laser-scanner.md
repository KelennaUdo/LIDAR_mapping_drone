# Laser scanner

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** a laser on top of the drone measures the distance to the
surfaces around it, ten times a second.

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

### Step by step

1. **The laser measures distances in many directions.** Each direction that hits
   a surface gives one dot.
2. **Gazebo puts the dots in one message.** This is one scan.
3. **The bridge converts the message for ROS 2** and sends it to the topic
   `/x500/lidar/points`.
4. **KISS-ICP, RTAB-Map and RViz read that topic.** They all get the same scan.

## What affects what

| If this changes | This happens | Because |
| --- | --- | --- |
| More rows or points | The map has more detail, but the computer works harder | Every dot has to be simulated and processed |
| Longer range | Far walls appear sooner | More surfaces are close enough to measure |
| Something blocks the laser | The area behind it is missing from the scan | The laser cannot pass through surfaces |
| The bridge stops | Motion tracking and mapping stop too | Neither gets new scans |

## The settings

| Setting | Value | What it means |
| --- | --- | --- |
| Around | 360 degrees, 360 points | It sees in every direction |
| Up and down | 30 degrees, 16 rows | It does not see far above or below itself |
| Range | 0.3 m to 30 m | Closer or further than this is ignored |
| Speed | 10 scans a second | |
| Noise | 0.01 m | Small random errors, because real sensors have them |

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

**Next part:** [Motion tracking](3-motion-tracking.md)
