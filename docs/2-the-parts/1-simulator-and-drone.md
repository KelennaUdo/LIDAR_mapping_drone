# Simulator and drone

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** PX4 controls the drone, Gazebo simulates the drone and the
room, and both run inside Docker.

## Who does what

| Tool | Its job |
| --- | --- |
| **Gazebo** | Simulates the room, the drone, gravity and the sensors |
| **PX4** | The autopilot. It keeps the drone steady and flies to the targets it is given |
| **QGroundControl** | Shows the drone's status, and can also give it commands |
| **Docker** | Runs PX4 and Gazebo in Ubuntu 24.04, because your computer runs Ubuntu 26.04 |

PX4 is the same software that flies real drones. Here it flies a simulated one,
which is called **SITL** (software in the loop).

## Step by step

1. **You or a program send PX4 a target position.**
2. **PX4 compares the target with its current position.** The difference tells
   it which way to move.
3. **PX4 sets the speed of each motor.** Faster motors give more lift. Different
   speeds on each side tilt the drone, and the tilt makes it move sideways.
4. **Gazebo calculates the result.** It uses the motor speeds, weight and gravity
   to work out the drone's new position.
5. **Gazebo sends new sensor readings to PX4.** PX4 uses them to update its
   position, then goes back to step 2.

This loop runs many times a second. That is why the drone holds still when the
target does not change.

## What affects what

| If this changes | This happens | Because |
| --- | --- | --- |
| The target moves | The drone tilts and flies towards it | PX4 always tries to remove the difference |
| The computer is too slow | The simulation runs slower than real time | Gazebo has to finish each calculation before the next |
| Gazebo stops | PX4 cannot fly | It no longer gets sensor readings |
| The drive is disconnected | Nothing starts | PX4 is stored on it |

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
drone model are used in place of PX4's own files, but only inside Docker.

## Try it

Fly without any mapping:

```bash
./src/px4_sitl_bringup/scripts/run_px4.sh simulation
```

**Go deeper:** [What the launcher does](../3-under-the-hood/1-launcher.md) ·
[Rebuild from scratch](../3-under-the-hood/4-rebuild-from-scratch.md) ·
**Next part:** [Laser scanner](2-laser-scanner.md)
