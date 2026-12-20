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

- **The drone flying itself.** A first version stopped during take-off, so this
  is being rebuilt from scratch. See [what happened](../3-under-the-hood/3-self-flying-attempt.md).
- **Fixing the map after a long flight.** The map can correct itself when the
  drone returns to a place it knows. We have seen this over a short stretch, but
  have not tested it on a long loop.
- **A real drone.** Everything so far is simulated.

## What to do next

This is a suggested order, not a fixed plan. Change it as you learn.

![Five small steps from mapping to flying itself](../diagrams/17-next-steps.svg)

| Step | What to do | You are done when |
| --- | --- | --- |
| 1 | [Fly the mapping demo](3-fly-it.md) and change nothing | You have a new saved map |
| 2 | Make a small program that flies to one point you type in | The drone reaches it and hovers |
| 3 | Ask the map whether that point is free | It says no to a point inside a wall |
| 4 | Plan a route around an obstacle and draw it in RViz | The line goes around, not through |
| 5 | Fly that route | The drone arrives and hovers |

For step 2, start from
[`offboard_control.cpp`](../../src/px4_offboard_control/src/offboard_control.cpp).
It already takes off, hovers and lands. [Flying from code](../2-the-parts/5-flying-from-code.md)
explains it.

## The branches so far

Each stage of the project was built on its own Git branch. Most branches started
from the end of the one before, so the work forms one line that leads to `main`.

![Every branch from June to December 2026, and what each one added](../diagrams/22-git-branches.svg)

| If you want to | Use this branch | Because |
| --- | --- | --- |
| Run or read the project | `main` | It has all the finished work |
| Build something new | A new branch made from `main` | `main` keeps working while you experiment |
| See the older X3 drone and its home-made flight controller | `feature/telemetry-sensors` | It is the last branch before the switch to PX4 |

The other branches show where each stage ended. They do not need to be merged.
`feature/3d-navigation` is the only one whose work is not in `main`, because
[navigation is being rebuilt from scratch](../3-under-the-hood/3-self-flying-attempt.md).

**Next:** [Fly it](3-fly-it.md)
