# LiDAR Mapping Drone

A simulated drone flies around a room, looks at it with a 3D laser scanner
(a **LiDAR**), and builds a 3D map while it flies.

![A drone flies, its laser looks around, and a 3D map appears](docs/diagrams/01-the-idea.svg)

Here it is working:

![Live 3D mapping demo](docs/media/live_3d_slam_demo.gif)

## Where the project is

The drone can map. The next goal is for it to fly itself.

![Mapping works, flying itself is next](docs/diagrams/02-where-we-are.svg)

## Start here

Been away for a while? Read these three, in order. They take about five
minutes each.

1. [How it works](docs/1-start-here/how-it-works.md): the whole project in a few pictures.
2. [Where we are](docs/1-start-here/where-we-are.md): what works, what doesn't, and what to do next.
3. [Fly it](docs/1-start-here/fly-it.md): start the simulator and make a map.

You can stop there. Open the rest only when you need it.

## Go deeper when you need to

![Choose a level depending on what you need](docs/diagrams/03-which-guide.svg)

### Level 2: understand one part

| Guide | The question it answers |
| --- | --- |
| [Simulator and drone](docs/2-the-parts/simulator-and-drone.md) | What is the drone flying in, and what keeps it steady? |
| [Laser scanner](docs/2-the-parts/laser-scanner.md) | How does the drone see the room? |
| [Motion tracking](docs/2-the-parts/motion-tracking.md) | How does it know how far it has moved? |
| [Map building](docs/2-the-parts/map-building.md) | How do scans become a map I can open later? |
| [Flying from code](docs/2-the-parts/flying-from-code.md) | How does a program tell the drone where to go? |

### Level 3: change it or fix it

| Guide | Open it when |
| --- | --- |
| [What the launcher does](docs/3-under-the-hood/launcher.md) | You want to change how things start, or find a log |
| [Topics and frames](docs/3-under-the-hood/topics-and-frames.md) | You are writing code that reads or sends data |
| [The self-flying attempt](docs/3-under-the-hood/self-flying-attempt.md) | You are ready to work on navigation |
| [Rebuild from scratch](docs/3-under-the-hood/rebuild-from-scratch.md) | You have a new computer or a new drive |

### Look things up

- [Commands](docs/reference/commands.md): Git, Docker, ROS 2 and the drive.
- [Troubleshooting](docs/reference/troubleshooting.md): what to check when something fails.
- [Lessons learned](docs/reference/lessons-learned.md): why the project is built this way.

## What is in this folder

| Folder | What it holds |
| --- | --- |
| `src/px4_sitl_bringup` | The launcher, the room, the drone model and the mapping settings |
| `src/px4_offboard_control` | Two small programs that fly the drone |
| `scripts` | The helper that connects the Seagate drive |
| `tools/odometry_comparison` | A tool that [checks the motion tracking](tools/odometry_comparison/README.md) |
| `docker/px4` | The file that defines the Docker image PX4 runs in |
| `docs` | These guides |

## Credits

Music in the full demo video: **Reach The Top** by Shane Ivers,
[Silverman Sound](https://www.silvermansound.com), CC BY 4.0.

The code is under the [MIT License](LICENSE).
