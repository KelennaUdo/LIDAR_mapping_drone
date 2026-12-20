# The self-flying attempt

[← README](../../README.md) · Level 3 · the full detail

In early September 2026, a first version of "pick a spot and fly there" was
tried in the simulator. It did not get past take-off, and it is not part of this
project. **Navigation is being rebuilt from scratch, in smaller steps.**

This page keeps only what is useful to know before starting again.

## What happened

![It accepted a goal and lifted off, then stopped during take-off](../diagrams/16-self-flying-attempt.svg)

1. The program received a goal and PX4 switched the motors on.
2. The drone started to take off.
3. The program stopped the flight, because the drone was more than 0.30 m from
   its target or had taken longer than 20 seconds.
4. Route planning never started, because it came after take-off.

This happened in all four automatic take-offs on September 10. The cause was not
found.

## What to do differently

| Do this | Because |
| --- | --- |
| Start with "fly to one typed point" | There are fewer parts, so a problem is easier to find |
| Test each step in the simulator before adding the next | All 27 code tests passed, but they did not use the simulator, so they missed the take-off problem |
| Record the target and the real position during take-off | Comparing them shows when and how far the drone moves away from its target |
| Draw the route before flying it | A wrong line on the screen is easier to fix than a wrong flight |

The steps for the new version are in
[Where we are](../1-start-here/2-where-we-are.md#what-to-do-next).
