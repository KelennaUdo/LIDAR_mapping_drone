# Simulator and drone

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** PX4 flies the drone, Gazebo pretends to be the world, and
Docker keeps both of them in their own box.

## Who does what

| Tool | Its job |
| --- | --- |
| **Gazebo** | Simulates the room, the drone, gravity and the sensors |
| **PX4** | The autopilot. It keeps the drone steady and flies to the targets it is given |
| **QGroundControl** | Shows the drone's status, and can also give it commands |
| **Docker** | Runs PX4 and Gazebo in Ubuntu 24.04, because your computer runs Ubuntu 26.04 |

PX4 is the same software that flies real drones. Here it flies a simulated one,
which is called **SITL** (software in the loop).

## The room

![A plan of the arena seen from above](../diagrams/07-the-arena.svg)

This is how it looks in Gazebo:

![The arena in Gazebo](../images/mapping_test_world.png)

The room is defined in
[`mapping_test.sdf`](../../src/px4_sitl_bringup/worlds/mapping_test.sdf).

## Where the files live

![What is on the computer and what is on the Seagate drive](../diagrams/06-where-things-live.svg)

This is why nothing flies without the Seagate drive. Your own code and these
guides are on the computer, so you can read and edit them without it.

PX4 is not changed by this project. When the simulator starts, our room and our
drone model are placed over PX4's own files inside the box only.

## Try it

Fly without any mapping:

```bash
./src/px4_sitl_bringup/scripts/run_px4.sh simulation
```

**Go deeper:** [What the launcher does](../3-under-the-hood/launcher.md) ·
[Rebuild from scratch](../3-under-the-hood/rebuild-from-scratch.md) ·
**Next part:** [Laser scanner](laser-scanner.md)
