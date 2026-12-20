# Fly it

[← README](../../README.md) · Level 1 · the only page you need to start the project

![The steps of a flying session across two terminals](../diagrams/05-a-flying-session.svg)

> These commands match the scripts as of December 19, 2026, but they have not
> been run again since September 13. The drive was not plugged in when this
> guide was written.

## Before you start

You need the **Seagate drive**, because the simulator lives on it. Run every
command from the project folder:

```bash
cd ~/LIDAR_mapping_drone
```

## 1. Connect the drive

Plug it in, then run:

```bash
./scripts/px4_workspace.sh connect
```

It may ask for your computer password. Look for this line near the end:
`Ready to launch PX4: yes`.

## 2. Start everything

```bash
./src/px4_sitl_bringup/scripts/run_px4.sh slam
```

Three windows open: **Gazebo** (the room), **QGroundControl** (drone status)
and **RViz** (the map). Wait until QGroundControl says **Ready**.

Type `slam` every time you want a map. Without it, the launcher tracks movement
but does not build a map.

## 3. Fly

Open a **second terminal** in the project folder:

```bash
./src/px4_offboard_control/scripts/run_offboard_teleop.sh
```

Keep this terminal selected while you press keys.

| Key | What it does |
| --- | --- |
| `T` | Take off |
| `W` `S` | Forward, backward |
| `A` `D` | Left, right |
| `R` `F` | Up, down |
| `Q` `E` | Turn left, turn right |
| `L` | Land |
| `H` | Show the keys again |
| `Shift+X` | Emergency: cut the motors at once |

One press moves the drone half a metre sideways or a quarter of a metre up or
down. If you stop pressing, it hovers. Fly slowly around the room, come back near the start, then land. You
should see the map grow in RViz.

## 4. Stop and save

1. Press `Ctrl+C` in the second terminal.
2. Press `Ctrl+C` in the first terminal. This saves the map, so let it finish.
3. Disconnect the drive, and unplug it only when the script says it is safe:

```bash
./scripts/px4_workspace.sh disconnect
```

Want to look at the map again? See
[opening a saved map](../2-the-parts/4-map-building.md#open-a-saved-map). Do it
before you disconnect the drive, because the maps are stored there.

## If something goes wrong

Check [Troubleshooting](../reference/troubleshooting.md).
