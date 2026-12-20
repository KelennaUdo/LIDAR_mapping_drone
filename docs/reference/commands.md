# Commands

[← README](../../README.md) · Look things up

Copy one command at a time. Jump to: [Drive](#drive) · [Git](#git) ·
[ROS 2](#ros-2) · [Docker](#docker) · [Disk space](#disk-space)

## Drive

| I want to | Command |
| --- | --- |
| Connect it | `./scripts/px4_workspace.sh connect` |
| Check it | `./scripts/px4_workspace.sh status` |
| Disconnect it safely | `./scripts/px4_workspace.sh disconnect` |

## Git

![Git in one picture](../diagrams/20-git-in-one-picture.svg)

| I want to | Command |
| --- | --- |
| See what I changed | `git status` |
| See the changes line by line | `git diff` |
| See which branch I am on | `git branch` |
| Switch branch | `git switch BRANCH` |
| Make a new branch | `git switch -c feature/NAME` |
| Pick a file to save | `git add PATH` |
| Check what I am about to save | `git diff --staged` |
| Save it | `git commit -m "What I did"` |
| Send it to GitHub for the first time | `git push -u origin BRANCH` |
| Send it again later | `git push` |
| Un-pick a file, keeping my edits | `git restore --staged PATH` |
| Put unfinished work aside | `git stash push --include-untracked -m "NOTE"` |
| Bring it back | `git stash pop` |
| See recent history | `git log --oneline --graph -15` |

**Stop and ask first:** `git reset --hard`, `git clean -fd`, `git push --force`
and `git restore PATH` can destroy work.

## ROS 2

Run this first in every new terminal:

```bash
source /opt/ros/lyrical/setup.bash
```

| I want to | Command |
| --- | --- |
| Build everything (drive connected, PX4 messages loaded) | `colcon build --symlink-install` |
| Build one package | `colcon build --symlink-install --packages-select NAME` |
| Use what I built | `source install/setup.bash` |
| List running programs | `ros2 node list` |
| List topics | `ros2 topic list -t` |
| See one message | `ros2 topic echo TOPIC --once` |
| See how often messages arrive | `ros2 topic hz TOPIC` |
| See what a message contains | `ros2 interface show TYPE` |
| List settings | `ros2 param list` |
| See how two frames relate | `ros2 run tf2_ros tf2_echo FRAME_A FRAME_B` |

A **bag** is a recording of topics that you can play back later. Bags are kept
in `bags/`, which Git ignores.

| I want to | Command |
| --- | --- |
| Record a flight | `ros2 bag record -o bags/NAME /clock /x500/lidar/points /fmu/out/vehicle_odometry` |
| See what is in a recording | `ros2 bag info bags/NAME` |
| Play it back | `ros2 bag play bags/NAME` |

Load PX4's message types before you record or play `/fmu/` topics:
`source /mnt/px4-workspace/px4_ros2_ws/install/setup.bash`.

## Docker

An **image** is a ready-made template. A **container** is a running copy of it.
The launcher makes a container when it starts and removes it when it stops.

| I want to | Command |
| --- | --- |
| See if the simulator is running | `sudo docker ps` |
| Check the image exists | `sudo docker image ls px4-sitl:v1.17.0` |
| Stop the simulator if its terminal is gone | `sudo docker stop --timeout 30 px4-sitl` |
| Read the PX4 link's log | `sudo docker logs px4-dds-agent` |
| Open a terminal inside | `sudo docker exec -it px4-sitl bash` |
| See how much space Docker uses | `sudo docker system df` |

**Stop and think first:** the `docker ... prune` commands can delete the PX4
image and things from other projects.

## Disk space

| I want to | Command |
| --- | --- |
| Free space on the computer | `df -h /` |
| Free space in the PX4 workspace | `df -h /mnt/px4-workspace` |
| See connected drives | `lsblk -o NAME,SIZE,LABEL,MOUNTPOINTS` |
| See what the graphics card is doing | `nvidia-smi` |
