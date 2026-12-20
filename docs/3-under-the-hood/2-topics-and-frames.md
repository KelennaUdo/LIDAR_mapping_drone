# Topics and frames

[← README](../../README.md) · Level 3 · the full detail

Use this page when you write code that reads or sends data.

## Topics

A **topic** is a named channel that programs post messages to.

| Topic | What it carries | Sent by |
| --- | --- | --- |
| `/clock` | Simulation time | Bridge |
| `/x500/lidar/points` | Laser scans (`PointCloud2`) | Bridge |
| `/kiss/odometry` | Estimated movement (`Odometry`) | KISS-ICP |
| `/kiss/local_map` | KISS-ICP's recent scans, deleted when it stops | KISS-ICP |
| `/rtabmap/mapData` | The saved places and the links between them | RTAB-Map |
| `/rtabmap/cloud_map` | The map as dots | RTAB-Map |
| `/rtabmap/octomap_binary` | The map as free, occupied and unknown cubes | RTAB-Map |
| `/fmu/out/...` | PX4's status and position, such as `/fmu/out/vehicle_odometry` | PX4 |
| `/fmu/in/offboard_control_mode` | Tells PX4 your program is running and sending positions | Your program |
| `/fmu/in/trajectory_setpoint` | Where the drone should be | Your program |
| `/fmu/in/vehicle_command` | Arm, change mode, land | Your program |

To see what is live right now:

```bash
source /opt/ros/lyrical/setup.bash
ros2 topic list -t
```

To read the `/fmu/` messages, also load PX4's message types:

```bash
source /mnt/px4-workspace/px4_ros2_ws/install/setup.bash
ros2 topic echo /fmu/out/vehicle_status_v1 --once
```

## Frames

A **frame** is a starting point and a set of directions for measuring positions.
The same wall can be 2 metres from the laser and 7 metres from the take-off spot.
Both are correct, but they are measured in different frames. ROS 2 stores how the
frames relate in a chain called **TF**, so programs can convert between them.

![The chain of frames in each mode](../diagrams/15-frames.svg)

In `slam` mode the project does not use Gazebo's true position. The drone has to
work out where it is from the laser alone, as a real one would.

In `odometry` mode the arrow to `odom_lidar` runs backwards on purpose.
`lidar_link` already has a parent, and a frame may only have one.

To print the link between two frames while the simulator is running:

```bash
ros2 run tf2_ros tf2_echo map lidar_link
```

## Two things that cause bugs

- **PX4 and ROS 2 point in different directions.** PX4 counts north, east, down.
  ROS 2 usually counts east, north, up. Convert before mixing them.
- **Use simulation time.** Programs that work with scans or the map need
  `use_sim_time` set to true. Otherwise their timestamps will not match.
