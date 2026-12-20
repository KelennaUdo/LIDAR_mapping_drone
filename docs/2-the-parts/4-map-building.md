# Map building

[← README](../../README.md) · Level 2 · understand one part

**In one sentence:** RTAB-Map places every scan on one big map, corrects it when
it recognises a place, and saves it to a file.

![The finished map of the room](../images/rtabmap_assembled_map.png)

## How it corrects itself

1. **RTAB-Map saves a place about once a second.** Each place holds a scan and the
   drone's estimated position.
2. **It links each place to the one before it.** The link is the movement that
   KISS-ICP measured.
3. **It compares the new scan with scans from places nearby.** It is looking for a
   place the drone has been before.
4. **If two scans match, it adds a link between those two places.** This is a
   **loop closure**.
5. **It adjusts all the positions so that every link fits.** This reduces the
   drift, because the new link shows how far off the path was.
6. **It redraws the map** using the corrected positions.

![Drift builds up, a place is recognised, and the path is corrected](../diagrams/10-fixing-drift.svg)

Fly back near the start before you land. It gives RTAB-Map a known place to find,
so it has a chance to correct the path.

So far we have seen this work over a short stretch only. A long loop has not
been tested on purpose yet.

## Free, occupied and unknown

The map is also stored as small cubes, 10 cm wide. This version is called an
**OctoMap**.

![The three kinds of space in the map](../diagrams/11-free-occupied-unknown.svg)

This matters for the next stage. A drone that flies itself should only fly
through space it knows is free. Unknown space might hide a wall.

## What affects what

| If this happens | The result is | Because |
| --- | --- | --- |
| Motion tracking is wrong | Walls look doubled or bent | Scans are placed using the wrong positions |
| You never return to a known place | Drift stays in the map | There is no extra link to correct it |
| You do not fly somewhere | It stays unknown | The laser never measured it |
| You close the terminal instead of pressing `Ctrl+C` | The map may not be saved properly | RTAB-Map needs time to finish writing the file |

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

**Next part:** [Flying from code](5-flying-from-code.md)
