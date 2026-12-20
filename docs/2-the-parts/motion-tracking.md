# Motion tracking

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** KISS-ICP compares each new scan with recent ones to work
out how far the drone has moved.

## The idea

![A new scan is slid until it lines up, and the slide is the movement](../diagrams/09-tracking-movement.svg)

Imagine two see-through drawings of the same room, made a moment apart. Slide
one until the walls match. How far you slid it is how far you moved.

This estimate of movement is called **odometry**.

## What it looks like

The trail is the path KISS-ICP thinks the laser took.

![KISS-ICP's recent map and path](../images/kiss_icp_map.png)

KISS-ICP keeps a small map too, but only to line up the next scan. It is
forgotten when the program stops. The map you keep is made by
[RTAB-Map](map-building.md).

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

## The weak spot

Every estimate has a tiny error, and the errors add up. Over a long flight the
drone's idea of where it is slowly slides away from the truth. This is called
**drift**. The next part is what fixes it.

**Next part:** [Map building](map-building.md)
