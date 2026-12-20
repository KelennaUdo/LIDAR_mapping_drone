# Motion tracking

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** KISS-ICP compares each new scan with recent ones to work
out how far the drone has moved.

## The idea

![A new scan is slid until it lines up, and the slide is the movement](../diagrams/09-tracking-movement.svg)

Between two scans, the walls do not move. Only the drone does. So if the walls
look 10 cm closer, the drone moved 10 cm towards them.

### Step by step

1. **A new scan arrives.**
2. **KISS-ICP guesses the new position.** It assumes the drone kept moving the
   way it was already moving.
3. **It matches each dot in the new scan to the nearest dot from recent scans.**
4. **It shifts and turns the new scan to make those pairs closer together.** It
   repeats steps 3 and 4 until the scan stops moving.
5. **The final position is the drone's new position.**
6. **It sends the result to `/kiss/odometry`** and adds the scan to its list of
   recent dots, ready for the next one.

This estimate of movement is called **odometry**.

## What it looks like

The trail is the path KISS-ICP thinks the laser took.

![KISS-ICP's recent map and path](../images/kiss_icp_map.png)

KISS-ICP keeps a small map too, but only to line up the next scan. It is
forgotten when the program stops. The map you keep is made by
[RTAB-Map](4-map-building.md).

## Can we trust it?

PX4 also estimates where the drone is, using different sensors. So we compared
the two on the same three-minute flight.

![Two separate estimates of one flight are compared](../diagrams/19-checking-the-tracker.svg)

![The two paths drawn on top of each other](../images/kiss_px4_trajectory.png)

| Result | Value |
| --- | --- |
| Typical difference (RMSE) | 0.126 m |
| Largest difference | 0.509 m |
| Difference at the end | 0.060 m |

<details>
<summary>See how the difference changed during the flight</summary>

![Position difference over time](../images/kiss_px4_error.png)

</details>

They agree closely. That is a good sign, but not proof: PX4's answer is also an
estimate, not the exact truth. To run the check yourself, see the
[comparison tool](../../tools/odometry_comparison/README.md).

## What affects what

| If this happens | The result is | Because |
| --- | --- | --- |
| The drone moves or turns quickly | Tracking is less accurate | Two scans in a row look more different, so dots are easier to match wrongly |
| The drone sees few surfaces | Tracking is less accurate | There are fewer dots to match |
| The area has no distinct shapes | Tracking can miss movement | A long flat wall looks the same as you move along it |
| The tracking is wrong | The map is wrong too | RTAB-Map places scans using this result |

## Why small errors matter

Each new position is worked out from the one before it. A small error in one step
is therefore still there in the next, and new errors are added to it. Over a long
flight the estimated position moves away from the true one. This is called
**drift**. RTAB-Map corrects it, as the next part explains.

**Next part:** [Map building](4-map-building.md)
