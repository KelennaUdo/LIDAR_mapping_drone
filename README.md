# LiDAR Mapping Drone

A simulated drone that builds a 3D map of a room while it flies. The map is made
from laser scanner (**LiDAR**) data alone, with no camera or GPS.

![Live 3D mapping demo](docs/media/live_3d_slam_demo.gif)

The project runs entirely in simulation. It uses PX4, the same autopilot
software that flies real drones, together with ROS 2 and Gazebo.

## How it works

![A drone flies, its laser looks around, and a 3D map appears](docs/diagrams/01-the-idea.svg)

1. **The drone flies** through a simulated room, controlled from the keyboard.
2. **The laser scans** the room ten times a second.
3. **KISS-ICP compares each scan with recent scans** to work out how far the
   drone moved.
4. **RTAB-Map uses that movement** to add each scan to the map in the right
   place. When it recognises somewhere it has already mapped, it corrects the
   map.
5. **The finished map is saved** and can be opened again later.

![The whole system](docs/diagrams/04-the-system.svg)

## Results

![The finished 3D map of the room](docs/images/rtabmap_assembled_map.png)

- The whole system runs live, from flight to finished map, with one command.
- KISS-ICP's position was compared with PX4's own estimate over a three-minute
  flight. The two typically differed by **0.13 m** (RMSE). PX4's position is also
  an estimate, so this shows agreement rather than exact accuracy.
  [See the comparison](docs/2-the-parts/3-motion-tracking.md#can-we-trust-it).

## Project status

Mapping works. The next goal is for the drone to fly itself to a chosen point
while avoiding obstacles.

![Mapping works, flying itself is next](docs/diagrams/02-where-we-are.svg)

An early self-flying version was tested but did not get past take-off.
[What was learned from it](docs/3-under-the-hood/3-self-flying-attempt.md).

## Built with

| Tool | What it does here |
| --- | --- |
| [PX4](https://px4.io) v1.17.0 | Flies the drone |
| [Gazebo](https://gazebosim.org) Harmonic | Simulates the drone, the room and the laser |
| [ROS 2](https://docs.ros.org) Lyrical | Passes data between the programs |
| [KISS-ICP](https://github.com/PRBonn/kiss-icp) v1.3.0 | Tracks the drone's movement from the laser scans |
| [RTAB-Map](https://introlab.github.io/rtabmap/) | Builds, corrects and saves the map |
| Docker | Runs PX4 and Gazebo on Ubuntu 24.04 |

The code in this repository connects these tools. It includes the launcher, the
simulated room, the drone model with its laser, the mapping settings, and two
C++ programs that fly the drone.

## Run it

This project was built for one computer, so it does not install in one step. It
needs Ubuntu 26.04, ROS 2 Lyrical, Docker and an NVIDIA graphics card. The
scripts also expect PX4 to be stored on an external drive.

- **Setting it up for the first time:** [Rebuild from scratch](docs/3-under-the-hood/4-rebuild-from-scratch.md)
- **Already set up:** [Fly it](docs/1-start-here/3-fly-it.md)

## Guides

The guides come in three levels, from simple to detailed. Within each level, the
numbers show the reading order.

![Choose a level depending on what you need](docs/diagrams/03-which-guide.svg)

**Level 1: the overview**

1. [How it works](docs/1-start-here/1-how-it-works.md): the full explanation, step by step
2. [Where we are](docs/1-start-here/2-where-we-are.md): what works and what comes next
3. [Fly it](docs/1-start-here/3-fly-it.md): start the simulator and make a map

**Level 2: one part at a time**

1. [Simulator and drone](docs/2-the-parts/1-simulator-and-drone.md): what the drone flies in and what controls it
2. [Laser scanner](docs/2-the-parts/2-laser-scanner.md): how the drone measures the room
3. [Motion tracking](docs/2-the-parts/3-motion-tracking.md): how it knows how far it has moved
4. [Map building](docs/2-the-parts/4-map-building.md): how scans become a map
5. [Flying from code](docs/2-the-parts/5-flying-from-code.md): how a program controls the drone

**Level 3: the full detail**

1. [What the launcher does](docs/3-under-the-hood/1-launcher.md)
2. [Topics and frames](docs/3-under-the-hood/2-topics-and-frames.md)
3. [The self-flying attempt](docs/3-under-the-hood/3-self-flying-attempt.md)
4. [Rebuild from scratch](docs/3-under-the-hood/4-rebuild-from-scratch.md)

**Reference**

- [Commands](docs/reference/commands.md)
- [Troubleshooting](docs/reference/troubleshooting.md)
- [Lessons learned](docs/reference/lessons-learned.md): the decisions behind the project

## Repository layout

| Folder | Contents |
| --- | --- |
| `src/px4_sitl_bringup` | The launcher, the room, the drone model and the mapping settings |
| `src/px4_offboard_control` | Two C++ programs that fly the drone |
| `scripts` | A helper that connects the external drive |
| `tools/odometry_comparison` | A tool that [compares KISS-ICP with PX4](tools/odometry_comparison/README.md) |
| `docker/px4` | The Docker image definition |
| `docs` | The guides |

## Credits and license

Music in the full demo video: **Reach The Top** by Shane Ivers,
[Silverman Sound](https://www.silvermansound.com), CC BY 4.0.

The code is released under the [MIT License](LICENSE).
