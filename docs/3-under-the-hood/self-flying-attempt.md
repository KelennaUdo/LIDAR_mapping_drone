# The self-flying attempt

[← README](../../README.md) · Level 3 · the full detail

In early September 2026 we wrote a first version of "pick a spot and fly there".
It was set aside on September 12 on the branch `feature/3d-navigation`. None of
it is in `main`.

## How far it got

![It accepted a goal and lifted off, then stopped during take-off](../diagrams/16-self-flying-attempt.svg)

This comes from the program's own logs of its four automatic take-offs on
September 10. An earlier version, which needed a manual take-off, also never
flew a route. Its planner turned down every goal it was given, usually because
the space around the drone was blocked or had not been seen yet.

## What it was meant to do

1. You send one 3D point.
2. The drone takes off to 2 metres.
3. A planner searches the OctoMap for a safe route.
4. The drone follows the route slowly, checking the map as it goes.
5. It hovers at the goal.

The route search is called **A\*** ("A star"). It tries nearby positions step by
step until it finds the shortest safe way through.

## What is worth reusing

| Piece | State |
| --- | --- |
| Route planner | Passed its code tests, including going around a pillar and over a wall |
| Checks for free space | Passed its code tests |
| Flying program | Passed its code tests, but stopped in take-off in the simulator. About 1,050 lines long |

All 27 tests passed on September 10. The tests use a stand-in for PX4, not the simulator, so they could
not catch what went wrong in the simulator.

## What to do differently

These are suggestions:

- **Start smaller.** Get "fly to one typed point" working before adding the map.
- **Find out why take-off stopped.** It gave up when the drone was more than
  0.30 m from its target, or after 20 seconds. Record the target and the real
  position during take-off and compare them.
- **Draw the route before flying it.** A wrong line in RViz is easier to fix
  than a wrong flight.

## Look at the old code

Read one file without leaving your current branch:

```bash
git show feature/3d-navigation:docs/NAVIGATION.md
```

List everything it added:

```bash
git diff --stat main...feature/3d-navigation
```
