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

The third job is the clever one. A scan only says "there is a wall 3 metres in
front of me". To draw that wall in the right place, you must know where the
drone was at that moment.

## The whole system

The same four jobs, with the real tool names:

![The whole system](../diagrams/04-the-system.svg)

**ROS 2** is how the programs on the right talk to each other. Each program
posts messages to named channels, called **topics**, and other programs listen.
A small helper called the **DDS Agent** carries messages between PX4 and ROS 2.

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

**Next:** [Where we are](where-we-are.md)
