---
title: Test drive
summary: "Drive the robot from the dashboard in your browser, or from the keyboard in a terminal, to check that everything works."
---

The MBot Classic runs ROS 2. When the control board is connected, the **micro-ROS agent** service starts by itself and links the board to ROS 2. There are two ways to drive: the **robot dashboard** in your browser (easiest), or a small keyboard program in a terminal.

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

You should see topics from the control board, such as `/odom`, `/imu`, `/encoders` and `/motor_vel`. If they are missing, see [My robot is not driving]({{ site.baseurl }}/docs/help/classic/#not-driving).

## 2. Drive from the dashboard

1. On your laptop, open `http://<robot-ip>` in your browser. Your laptop must be on the same network as the robot.
2. Set **Speed** to about 40 % or lower.
3. Hold an arrow button, or hold <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or the arrow keys. Let go to stop. <kbd>Space</kbd> also stops.
{: .steps}

{% include gallery.html dir="/assets/images/dashboard/" files="dashboard-overview.jpg" captions="The robot dashboard: drive pad on the right" size="wide" %}

More about every part of the page: [Robot dashboard]({{ site.baseurl }}/docs/guides/dashboard/).

## 3. Or drive with the keyboard in a terminal

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

1. Press <kbd>x</kbd> a few times to lower the speed to about 0.2, so the robot does not race off.
2. Drive with these keys. The terminal must be selected (click inside it first). Use **lowercase** keys: with Shift or Caps Lock on, the keys mean something else.
{: .steps}

| Key | Moves the robot |
|---|---|
| <kbd>i</kbd> | Forward |
| <kbd>,</kbd> | Backward |
| <kbd>j</kbd> / <kbd>l</kbd> | Turn left / turn right |
| <kbd>k</kbd> | Stop |

Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to quit.

**It worked if** the robot drives where you tell it. It may not go perfectly straight. If your calibration looked right, that is usually tuning (PID gains), which your course covers later.

> **Not driving, or driving very crooked?** See [Classic help]({{ site.baseurl }}/docs/help/classic/#not-driving).
{: .warn}

## 4. See the robot's data (optional)

The [dashboard]({{ site.baseurl }}/docs/guides/dashboard/) already shows the lidar, camera and battery. For plots, the raw ROS 2 topics and the full robot model, use [Foxglove]({{ site.baseurl }}/docs/guides/ros2-tools/#foxglove) in your web browser. Neither needs a desktop on the robot.

## You are set up

<div class="cards">
  <a class="card" href="{{ '/docs/guides/dashboard/' | relative_url }}"><span class="card-title">Robot dashboard</span><p class="card-text">Drive, lidar, camera and battery in your browser.</p></a>
  <a class="card" href="{{ '/docs/guides/ros2-tools/' | relative_url }}"><span class="card-title">ROS 2 tools</span><p class="card-text">Topics, services, Foxglove and handy commands for the Classic.</p></a>
  <a class="card" href="{{ '/docs/guides/software-features/' | relative_url }}"><span class="card-title">What is on the robot</span><p class="card-text">Every tool and when to use it.</p></a>
  <a class="card" href="{{ '/docs/help/classic/' | relative_url }}"><span class="card-title">Classic help</span><p class="card-text">Fixes for common problems.</p></a>
</div>
