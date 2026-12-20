# Map building

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** RTAB-Map places every scan on one big map, corrects it when
it recognises a place, and saves it to a file.

![The finished map of the room](../images/rtabmap_assembled_map.png)

## How it corrects itself

Motion tracking drifts a little. RTAB-Map remembers places along the way. When
it recognises one, it can pull the whole path back into line.

![Drift builds up, a place is recognised, and the path is corrected](../diagrams/10-fixing-drift.svg)

That is why you should fly back near the start before landing.

So far we have seen this work over a short stretch only. A long loop has not
been tested on purpose yet.

## Free, occupied and unknown

The map is also stored as small cubes, 10 cm wide. This version is called an
**OctoMap**.

![The three kinds of space in the map](../diagrams/11-free-occupied-unknown.svg)

This matters for the next stage. A drone that flies itself should only fly
through space it knows is free. Unknown space might hide a wall.

## Open a saved map

Maps are saved on the Seagate drive, one file for each flight. Find the newest:

```bash
ls -1t /mnt/px4-workspace/rtabmap_maps/*.db | head -n 1
```

Open it, using the path that was printed:

```bash
rtabmap-databaseViewer /mnt/px4-workspace/rtabmap_maps/YOUR_MAP.db
```

Then, in the window:

1. Choose **Yes** when it asks about using the database parameters.
2. Open **Edit → View 3D map**.
3. Untick **From RGB-D images**. This map comes from a laser, not a camera.
4. Press **OK**.

The title may say `Clouds (1 nodes)`. That is normal. It means all the scans
were joined into one picture.

## The settings

They are in [`rtabmap.yaml`](../../src/px4_sitl_bringup/config/rtabmap.yaml),
with a comment above each group. Leave them alone unless you can point to a
problem in the map that blocks the next stage.

**Next part:** [Flying from code](flying-from-code.md)
