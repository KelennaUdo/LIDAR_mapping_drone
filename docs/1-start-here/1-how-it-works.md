# How it works

[← README](../../README.md) · Level 1 · about 5 minutes

## The idea

![A drone flies, its laser looks around, and a 3D map appears](../diagrams/01-the-idea.svg)

Nothing here is a physical drone. The drone, the room and the laser are all
simulated on the computer. That makes it safe to crash and quick to try again.

## The four jobs

The project is four jobs done one after another:

| Job | In plain words | The tool that does it |
| --- | --- | --- |
| Fly | Keep the drone in the air and go where it is told | PX4, inside the Gazebo simulator |
| Scan | Measure the distance to everything around it | A simulated 3D LiDAR |
| Track movement | Work out how far the drone moved since the last scan | KISS-ICP |
| Build the map | Put all the scans together in the right places | RTAB-Map |

## Step by step

1. **The laser scans.** It measures the distance to every surface it can see,
   ten times a second.
2. **KISS-ICP compares the new scan with recent scans.** The difference between
   them shows how far the drone moved.
3. **RTAB-Map adds the scan to the map.** It needs the movement from step 2,
   because a scan only gives distances from the drone. Without the drone's
   position, there is no way to know where a wall belongs on the map.
4. **RTAB-Map checks for places it has already mapped.** When it finds one, it
   corrects the path and the map.
5. **The map is saved when you stop.**

These steps repeat for the whole flight.

## What affects what

Each job uses the result of the one before it, so a problem early on spreads to
everything after it.

![One problem passes from step to step until it reaches the map](../diagrams/21-what-affects-what.svg)

This tells you where to look. If the map is wrong, check the movement first,
then the scans.

## The whole system

The same jobs, with the real tool names:

![The whole system](../diagrams/04-the-system.svg)

**ROS 2** passes data between the programs on the right. A program sends data to
a named channel, called a **topic**. Any program that needs that data reads the
same topic. The **DDS Agent** passes messages between PX4 and ROS 2, because PX4
does not use ROS 2 directly.

## Words you will keep seeing

| Word | Meaning |
| --- | --- |
| LiDAR | A laser scanner that measures distances in many directions |
| Point cloud | One scan: thousands of dots where the laser hit something |
| Odometry | An estimate of how far you have moved |
| SLAM | Building a map while working out where you are on it |
| OctoMap | The map stored as small cubes: free, occupied or unknown |
| SITL | "Software in the loop": the real autopilot software flying a simulated drone |
| X500 | The drone model we fly |
| QGroundControl | The window that shows the drone's status |
| RViz | The window that shows the scans and the map |

**Next:** [Where we are](2-where-we-are.md)
