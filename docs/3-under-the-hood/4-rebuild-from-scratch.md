# Rebuild from scratch

[← README](../../README.md) · Level 3 · the full detail

You only need this page for a **new computer or a new drive**. If the project
already runs, go to [Fly it](../1-start-here/3-fly-it.md).

![The six steps, in order](../diagrams/18-rebuild-order.svg)

> This page was checked against the project's scripts, not by doing a full
> rebuild. Where the original commands were never written down, it says so.

## 1. Set up the computer

| You need | Version used |
| --- | --- |
| Ubuntu | 26.04 |
| ROS 2, with RTAB-Map and `ros_gz_bridge` | Lyrical |
| Docker Engine | 29.6.2 |
| NVIDIA Container Toolkit | 1.19.1 |
| QGroundControl | Saved as `~/Applications/QGroundControl/QGroundControl.AppImage` |

The launcher needs an NVIDIA graphics card. Check that Docker can see it:

```bash
sudo docker run --rm --runtime=nvidia --gpus all ubuntu:24.04 nvidia-smi
```

## 2. Set up the drive

The drive helper looks for:

- a drive labelled `Seagate Backup Plus drive`
- a 30 GB file on it called `PX4_LINUX_WORKSPACE.img`, holding an ext4 (Linux) file system

The commands that first made that file were not written down. To use a different
drive or name, change the settings at the top of
[`px4_workspace.sh`](../../scripts/px4_workspace.sh).

On an existing drive, this is all you need:

```bash
./scripts/px4_workspace.sh connect
```

On a new, empty one, `connect` mounts the file and then stops to say PX4 is
missing. That is expected. Step 3 adds it.

## 3. Download PX4

```bash
git clone --branch v1.17.0 --recursive https://github.com/PX4/PX4-Autopilot.git /mnt/px4-workspace/PX4-Autopilot
```

Check the version. It should print `v1.17.0`:

```bash
git -C /mnt/px4-workspace/PX4-Autopilot describe --tags --exact-match
```

## 4. Build the Docker image

```bash
./docker/px4/build_image.sh
```

This makes `px4-sitl:v1.17.0`, about 4.7 GB on the computer's own disk. You only
do it again if the Dockerfile changes.

## 5. Build the helper tools

All three live on the drive, under `/mnt/px4-workspace`.

**DDS Agent** (passes messages between PX4 and ROS 2). Version `v2.4.3`. The
build commands were not written down, so follow
[PX4's guide](https://docs.px4.io/main/en/middleware/uxrce_dds). It runs inside
the Docker image, so build it there. The launcher expects to find
`Micro-XRCE-DDS-Agent/build/MicroXRCEAgent`.

**px4_msgs** (PX4's message types). Branch `release/1.17` of
[PX4/px4_msgs](https://github.com/PX4/px4_msgs), built with ROS 2 Lyrical. The
build commands were not written down. The flight programs expect to find
`px4_ros2_ws/install/setup.bash`.

**KISS-ICP** (motion tracking). Version `v1.3.0`:

```bash
mkdir -p /mnt/px4-workspace/kiss_icp_ws/src
```
```bash
git clone --branch v1.3.0 --depth 1 https://github.com/PRBonn/kiss-icp.git /mnt/px4-workspace/kiss_icp_ws/src/kiss-icp
```

Ubuntu 26.04 needs one small fix first. In
`/mnt/px4-workspace/kiss_icp_ws/src/kiss-icp/ros/CMakeLists.txt`, change
`LANGUAGES CXX` to `LANGUAGES C CXX`. Then build:

```bash
source /opt/ros/lyrical/setup.bash
cd /mnt/px4-workspace/kiss_icp_ws
colcon build --packages-select kiss_icp --symlink-install --cmake-clean-cache
```

## 6. Build this project

```bash
cd ~/LIDAR_mapping_drone
source /opt/ros/lyrical/setup.bash
source /mnt/px4-workspace/px4_ros2_ws/install/setup.bash
colcon build --symlink-install
```

Success ends with `Summary: 2 packages finished`. Then
[fly it](../1-start-here/3-fly-it.md).
