---
title: Test drive
summary: "Drive the robot from the keyboard in the VS Code terminal to check that everything works."
---

The MBot Classic runs ROS 2. When the control board is connected, the **micro-ROS agent** service starts by itself and links the board to ROS 2. You drive with a small keyboard program over SSH.

> **Put the robot on the floor** on a flat surface. Never drive it on a table.
{: .danger}

## 1. Check the robot software is running

In the VS Code terminal on the robot, run:

```bash
ros2 topic list
```

You should see topics from the control board, such as `/odom`, `/imu`, `/encoders` and `/motor_vel`. If they are missing, see [My robot is not driving]({{ site.baseurl }}/docs/help/classic/#not-driving).

## 2. Drive with the keyboard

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

## 3. See the robot's data (optional)

To see the lidar, camera and odometry from your laptop, use [Foxglove]({{ site.baseurl }}/docs/guides/ros2-tools/#foxglove) in your web browser. It needs no desktop on the robot.

## You are set up

<div class="cards">
  <a class="card" href="{{ '/docs/guides/ros2-tools/' | relative_url }}"><span class="card-title">ROS 2 tools</span><p class="card-text">Topics, services, Foxglove and handy commands for the Classic.</p></a>
  <a class="card" href="{{ '/docs/guides/software-features/' | relative_url }}"><span class="card-title">What is on the robot</span><p class="card-text">Every tool and when to use it.</p></a>
  <a class="card" href="{{ '/docs/help/classic/' | relative_url }}"><span class="card-title">Classic help</span><p class="card-text">Fixes for common problems.</p></a>
</div>
