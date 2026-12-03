---
title: ROS 2 tools (Classic)
summary: "The everyday commands for the MBot Classic: check topics, drive, see data in Foxglove, and turn the lidar on and off."
---

> **MBot Classic only.** The Classic runs ROS 2 Jazzy on Ubuntu 24.04. The Omni runs the older LCM software and uses the [command line tools]({{ site.baseurl }}/docs/guides/cli-tools/) and the [MBot web app]({{ site.baseurl }}/docs/guides/drive/) instead.
{: .note}

Run every command below in a terminal **on the robot** (VS Code terminal or SSH).

> **Just want a quick look?** The [robot dashboard]({{ site.baseurl }}/docs/guides/dashboard/) shows the lidar, camera and battery in your browser with nothing to start. [`mbot doctor`]({{ site.baseurl }}/docs/guides/mbot-doctor/) checks every part of the robot at once. Use the commands below when you need the ROS 2 details.
{: .tip}

## Check the robot is talking

| Command | What it shows |
|---|---|
| `ros2 topic list` | Every topic. With the firmware running you see `/odom`, `/imu`, `/encoders`, `/motor_vel`, `/battery_adc` and `/tf`. |
| `ros2 topic echo /odom` | The robot's position from the wheel encoders, as it updates. |
| `ros2 topic hz /odom` | How often a topic updates. If it stops, the control board stopped sending. |
| `ros2 service list` | Every service, for example `/reset_odometry` and `/lidar_power`. |
| `systemctl status mbot-microros-agent` | Whether the link between the control board and ROS 2 is running. |

Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to stop a command that keeps printing.

## Drive with the keyboard

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Press <kbd>x</kbd> a few times to slow down first. Then <kbd>i</kbd> forward, <kbd>,</kbd> backward, <kbd>j</kbd> / <kbd>l</kbd> turn, <kbd>k</kbd> stop. Use lowercase keys (no Shift, no Caps Lock).

## Reset the odometry

Odometry builds up error over time. To set the position back to zero, for example before a new test:

```bash
ros2 service call /reset_odometry std_srvs/srv/Trigger
```

## Turn the lidar off and on

A spinning lidar is loud and drains the battery. If you do not need it, unplug its micro USB cable from the Raspberry Pi (the way it is wired in the [Classic build guide]({{ site.baseurl }}/docs/classic/hardware/wiring/)).

If your lidar is powered from the control board instead, the firmware can switch it:

```bash
ros2 service call /lidar_power std_srvs/srv/SetBool "{data: false}"   # off
ros2 service call /lidar_power std_srvs/srv/SetBool "{data: true}"    # on
```

## Set up the MBot ROS 2 workspace

The lidar driver, camera driver and robot model are in [mbot_ros2_ws](https://github.com/mbot-project/mbot_ros2_ws). Build it once:

```bash
mkdir -p ~/mbot_ws && cd ~/mbot_ws
git clone --recurse-submodules https://github.com/mbot-project/mbot_ros2_ws.git src
sudo apt update
rosdep install -y --from-paths src --ignore-src --rosdistro $ROS_DISTRO --skip-keys=libcamera
colcon build --symlink-install
echo "source $PWD/install/local_setup.bash" >> ~/.bashrc
source install/local_setup.bash
```

> **Students:** if your course gives you its own copy (fork), clone that one instead.
{: .tip}

Then start the lidar driver, robot model and transforms with:

```bash
ros2 launch mbot_bringup mbot_bringup.launch.py
```

A warning like `1 package had stderr output: sllidar_ros2` during the build is normal.

## Foxglove

**Foxglove** shows robot data (lidar, camera, odometry, plots, the robot model) in your **web browser**. It runs on your laptop and talks to a small program on the robot (the Foxglove bridge). Use it instead of RViz or rqt.

1. If it is not installed yet, install the bridge on the robot:
   ```bash
   sudo apt update
   sudo apt install ros-$ROS_DISTRO-foxglove-bridge
   ```
2. Start the bridge on the robot:
   ```bash
   ros2 launch foxglove_bridge foxglove_bridge_launch.xml
   ```
3. In a second terminal, start the robot drivers if you need the lidar and model:
   ```bash
   ros2 launch mbot_bringup mbot_bringup.launch.py
   ```
4. On your laptop, open [app.foxglove.dev](https://app.foxglove.dev/) and sign in (your UM Google account works).
5. Choose **Open connection → Foxglove WebSocket**. Replace `localhost` with your robot's IP address, keep port `8765`, and click **Open**.
{: .steps}

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/xWfMV1e5gKg?autoplay=1&mute=1&loop=1&playlist=xWfMV1e5gKg&playsinline=1&rel=0" title="Foxglove with the MBot" loading="lazy" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

## Test the camera

```bash
rpicam-hello --list-cameras          # is a camera detected?
rpicam-still -t 1 -o ~/test.jpg      # take a photo, open it in VS Code
```

The photo is upside down. That is expected.

> **Do not unplug or swap the camera while the robot is on.** Turn the robot off, wait 30 seconds, change the camera or cable, then turn it on again.
{: .warn}

## Read the control board output

```bash
sudo minicom -D /dev/mbot_debug -b 115200
```

Shows the status table the firmware prints. Quit with <kbd>Ctrl</kbd>+<kbd>A</kbd>, then <kbd>X</kbd>, then <kbd>Enter</kbd>.
