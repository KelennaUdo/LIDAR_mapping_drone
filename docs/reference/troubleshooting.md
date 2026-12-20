# Troubleshooting

[← README](../../README.md) · Look things up

Find the message or the problem you see.

## Starting

| You see | What it means | What to do |
| --- | --- | --- |
| `PX4 checkout not found` | The drive is not connected | `./scripts/px4_workspace.sh connect` |
| `Seagate drive not found by label` | Ubuntu has not noticed the drive | Plug it in again, wait a few seconds, retry |
| `Docker image not found` | The image PX4 runs in is not on this computer | `./docker/px4/build_image.sh` with the drive connected |
| `Docker container name is already in use` | The last session did not close fully | `./scripts/px4_workspace.sh disconnect`, then connect again |
| `KISS-ICP is already running` or `RTAB-Map is already running` | A program was left over | Run the stop command printed in the message |
| `Project install setup not found` | Your code has not been built | Follow [step 6 of the rebuild guide](../3-under-the-hood/4-rebuild-from-scratch.md#6-build-this-project) |
| It asks for a password | Docker and the drive need admin rights | Type your computer password. This is normal |

## Flying

| Problem | Check |
| --- | --- |
| `T` does nothing | Is the keyboard-control terminal selected? Does QGroundControl say Ready? |
| Keys move nothing after landing | Press `Ctrl+C` and start keyboard control again |
| The drone stops climbing or dropping | Keyboard control keeps it between 0.3 m and 10 m |

## Mapping

| Problem | Check |
| --- | --- |
| No map appears | Did you type `slam`? Without it, no map is built |
| The map looks doubled or bent | Motion tracking was probably wrong. Fly more slowly and turn gently, so each scan looks similar to the last |
| RViz is empty | Are scans arriving? `ros2 topic hz /x500/lidar/points` should show about 10 |
| The map stops early | Look at the end of `/tmp/px4-rtabmap.log` |

Other logs are listed in [the launcher guide](../3-under-the-hood/1-launcher.md#logs).

## Disconnecting

| Problem | What to do |
| --- | --- |
| `target is busy` | A program or terminal is still using the drive. Type `cd ~` in each terminal and close RTAB-Map windows |
| You want to see what is using it | `fuser -vm /mnt/px4-workspace` |

Do not unplug the drive until the script says it is safe. Do not force it to
unmount either, because the last map might not be fully saved.

## Connecting by hand

Only if the helper script fails. Mount the Seagate drive by clicking it in the
Files app, then run these three commands:

```bash
sudo mkdir -p /mnt/px4-workspace
```
```bash
sudo mount -o loop,rw "/run/media/$USER/Seagate Backup Plus drive/PX4_LINUX_WORKSPACE.img" /mnt/px4-workspace
```
```bash
sudo chown "$USER:$USER" /mnt/px4-workspace
```
