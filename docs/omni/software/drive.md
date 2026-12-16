---
title: Test drive
summary: "Drive the robot from the dashboard in your browser, or from the keyboard in a terminal, to check that everything works."
---

The MBot Omni runs ROS 2. When the control board is connected, the **micro-ROS agent** service starts by itself and links the board to ROS 2. There are two ways to drive: the **robot dashboard** in your browser (easiest), or a small keyboard program in a terminal.

> **Put the robot on the floor** on a flat surface. Never drive it on a table.
{: .danger}

## 1. Check the robot

In the VS Code terminal on the robot, run:

```bash
mbot doctor
```

The summary at the top should say **ALL GOOD**, and the **Pico** and **Control board** sections should have ✓ marks. If not, see [Check-up with mbot doctor]({{ site.baseurl }}/docs/guides/mbot-doctor/). Press <kbd>q</kbd> to quit.

You can also check the ROS 2 topics:

```bash
ros2 topic list
```

You should see topics from the control board, such as `/odom`, `/imu`, `/encoders` and `/motor_vel`. If they are missing, see [My robot is not driving]({{ site.baseurl }}/docs/help/omni/#not-driving).

## 2. Drive from the dashboard

1. On your laptop, open `http://<robot-ip>` in your browser. Your laptop must be on the same network as the robot.
2. Set **Speed** to about 40 % or lower.
3. Hold an arrow button, or hold the keys below. Let go to stop. <kbd>Space</kbd> also stops.
{: .steps}

| Key | Moves the robot |
|---|---|
| <kbd>W</kbd> / <kbd>S</kbd> | Forward / backward |
| <kbd>A</kbd> / <kbd>D</kbd> | Slide left / right |
| <kbd>Q</kbd> / <kbd>E</kbd> | Turn left / turn right |

More about every part of the page: [Robot dashboard]({{ site.baseurl }}/docs/guides/dashboard/).

## 3. Or drive with the keyboard in a terminal

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

1. Press <kbd>x</kbd> a few times to lower the speed to about 0.2, so the robot does not race off.
2. Drive with these keys. The terminal must be selected (click inside it first).
{: .steps}

| Key | Moves the robot |
|---|---|
| <kbd>i</kbd> | Forward |
| <kbd>,</kbd> | Backward |
| <kbd>j</kbd> / <kbd>l</kbd> | Turn left / turn right |
| <kbd>Shift</kbd>+<kbd>J</kbd> / <kbd>Shift</kbd>+<kbd>L</kbd> | Slide left / right |
| <kbd>k</kbd> | Stop |

Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to quit.

**It worked if** the robot drives where you tell it. It may not go perfectly straight. If it turns when it should drive straight, check first that you used the files for your wheel size and encoder. If you did, it is usually tuning (PID gains), which your course covers later.

> **Not driving, or driving very crooked?** See [Omni help]({{ site.baseurl }}/docs/help/omni/#not-driving).
{: .warn}

## 4. See the lidar and the robot model (optional)

The [dashboard]({{ site.baseurl }}/docs/guides/dashboard/) already shows the lidar, camera and battery. For plots, the raw ROS 2 topics and the full robot model, use [Foxglove]({{ site.baseurl }}/docs/guides/ros2-tools/#foxglove) in your web browser.

On the Omni, the lidar driver and the robot model start with:

```bash
ros2 launch mbot_omni bringup.launch.py
```

> **"package 'sllidar_ros2' not found"?** The lidar driver comes from your course workspace (`~/mbot_ws`). Build it first, as your course tells you, then run `source ~/mbot_ws/install/local_setup.bash`.
{: .tip}

## You are set up

<div class="cards">
  <a class="card" href="{{ '/docs/guides/dashboard/' | relative_url }}"><span class="card-title">Robot dashboard</span><p class="card-text">Drive, lidar, camera and battery in your browser.</p></a>
  <a class="card" href="{{ '/docs/guides/ros2-tools/' | relative_url }}"><span class="card-title">ROS 2 tools</span><p class="card-text">Topics, services, Foxglove and other useful commands.</p></a>
  <a class="card" href="{{ '/docs/guides/software-features/' | relative_url }}"><span class="card-title">What is on the robot</span><p class="card-text">Every tool and when to use it.</p></a>
  <a class="card" href="{{ '/docs/help/omni/' | relative_url }}"><span class="card-title">Omni help</span><p class="card-text">Fixes for common problems.</p></a>
</div>
