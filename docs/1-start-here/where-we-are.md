# Where we are

[← README](../../README.md) · Level 1 · about 5 minutes

*Last updated December 19, 2026. The last flight was on September 13, 2026.*

![Mapping works, flying itself is next](../diagrams/02-where-we-are.svg)

## What works

One command starts the simulator, the scanner, the motion tracking and the
mapping. You fly with the keyboard, the map grows on screen, and it is saved
when you stop.

![The finished map of the room](../images/rtabmap_assembled_map.png)

## What has not been shown yet

- **The drone flying itself.** An early version exists, but it never got past
  take-off in the simulator. See [the self-flying attempt](../3-under-the-hood/self-flying-attempt.md).
- **Fixing the map after a long flight.** The map can correct itself when the
  drone returns to a place it knows. We have seen this over a short stretch, but
  have not tested it on a long loop.
- **A real drone.** Everything so far is simulated.

## What to do next

This is a suggested order, not a fixed plan. Change it as you learn.

![Five small steps from mapping to flying itself](../diagrams/17-next-steps.svg)

| Step | What to do | You are done when |
| --- | --- | --- |
| 1 | [Fly the mapping demo](fly-it.md) and change nothing | You have a new saved map |
| 2 | Make a small program that flies to one point you type in | The drone reaches it and hovers |
| 3 | Ask the map whether that point is free | It says no to a point inside a wall |
| 4 | Plan a route around an obstacle and draw it in RViz | The line goes around, not through |
| 5 | Fly that route | The drone arrives and hovers |

For step 2, start from
[`offboard_control.cpp`](../../src/px4_offboard_control/src/offboard_control.cpp).
It already takes off, hovers and lands. [Flying from code](../2-the-parts/flying-from-code.md)
explains it.

## Where the older work is

Each stage of the project has its own Git branch.

| Branch | What it holds |
| --- | --- |
| `main` | The working mapping project |
| `feature/3d-navigation` | The self-flying attempt. On December 19, 2026 it was only on Kelenna's computer, not on GitHub |
| `feature/telemetry-sensors` | The earlier X3 drone with a home-made flight controller |

The other `feature/` branches are older steps on the way to `main`.

**Next:** [Fly it](fly-it.md)
