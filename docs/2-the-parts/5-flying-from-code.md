# Flying from code

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** your program says where the drone should be, and PX4 does
the flying.

PX4 calls this **Offboard** mode: the targets come from outside the autopilot.

## Two programs that already work this way

| Program | What it does | Where the targets come from |
| --- | --- | --- |
| `offboard_teleop` | Lets you fly by hand | Your key presses |
| `offboard_control` | Takes off, hovers and lands by itself | Numbers in the program |

## The simplest one, step by step

![The steps inside offboard_control](../diagrams/12-automatic-flight.svg)

1. **The program starts sending messages to PX4, 10 times a second.** One says
   "I am sending positions". The other holds the target position.
2. **It waits one second.** PX4 only allows Offboard mode if those messages are
   already arriving.
3. **It asks for Offboard mode, then asks to switch the motors on.**
4. **PX4 flies to the target.** The program keeps sending the same target, so the
   drone climbs and then hovers.
5. **After 15 seconds, it asks PX4 to land** and stops sending targets.

Two rules explain most of the code:

1. **Never stop sending.** If the messages stop, PX4 leaves Offboard mode and uses
   its own safety action. It does this because a program that has crashed can no
   longer control the drone.
2. **Down is positive.** PX4 counts north, east and **down**. So 2 metres up is
   written as `z = -2`.

Read it in [`offboard_control.cpp`](../../src/px4_offboard_control/src/offboard_control.cpp).
It is the best file to start with, because it has comments all the way through.
Start at `control_loop()`.

## What affects what

| If your program does this | This happens | Because |
| --- | --- | --- |
| Changes the target | The drone flies to the new position | PX4 always flies towards the latest target |
| Sends the same target | The drone hovers | There is no difference left to remove |
| Stops sending | PX4 uses its safety action | It can no longer tell whether the program is running |
| Sends a positive `z` | The target is below the start | PX4 counts down as positive |
| Runs at the same time as another flight program | The drone gets conflicting targets | PX4 listens to both |

## Try it

Start the simulator first and wait for **Ready**. Then, in a second terminal:

```bash
./src/px4_offboard_control/scripts/run_offboard_control.sh
```

The drone climbs to 2 metres, hovers, and lands after 15 seconds. Run this or
keyboard control, never both at once.

To change the height or the time:

```bash
./src/px4_offboard_control/scripts/run_offboard_control.sh target_altitude_m:=3.0 flight_duration_s:=20.0
```

## After you change the code

Connect the drive, then build:

```bash
source /opt/ros/lyrical/setup.bash
source /mnt/px4-workspace/px4_ros2_ws/install/setup.bash
colcon build --packages-select px4_offboard_control --symlink-install
```

Success ends with `Summary: 1 package finished`.

## Keep in mind

These programs are for learning in the simulator. They do not check whether PX4
accepted a command, and they do not look for obstacles.

**Go deeper:** [Topics and frames](../3-under-the-hood/2-topics-and-frames.md) ·
[The self-flying attempt](../3-under-the-hood/3-self-flying-attempt.md)
