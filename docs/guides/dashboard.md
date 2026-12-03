---
title: Robot dashboard (Classic)
summary: "A web page served by the robot. Open it in your laptop's browser to drive, see the lidar and camera, and check the battery and Wi-Fi. Nothing to install."
---

> **MBot Classic headless image.** The pictures on this page are from image Build-11 (2026-11-02). The Omni has its own [web app]({{ site.baseurl }}/docs/guides/drive/).
{: .note}

{% include gallery.html dir="/assets/images/dashboard/" files="dashboard-overview.jpg" captions="The Robot tab: 3D view with the lidar on the left, drive pad and camera on the right" size="wide" %}

## Open the dashboard

1. Your laptop must be on the **same network** as the robot (MWireless, home Wi-Fi, or the robot's hotspot).
2. Get the robot's IP address from its screen. See [Find your robot's IP]({{ site.baseurl }}/docs/guides/find-ip/).
3. In your laptop's browser, go to `http://<robot-ip>`, for example `http://10.1.2.3`. Type `http://`, not `https://`.
{: .steps}

**Tip:** the address is also printed when you log in with SSH, next to **Dashboard**, and in [`mbot doctor`]({{ site.baseurl }}/docs/guides/mbot-doctor/) under **Running now**.

## The top bar

| Part | What it shows |
|---|---|
| Robot name and IP | Which robot you are looking at. Check this when several robots are on the same network. |
| Network and **Up** time | The Wi-Fi the robot is on, and how long it has been running. |
| **Robot**, **Checks**, **Setup** | The three tabs. This page covers the **Robot** tab. |
| Status (for example **All good**) | A quick summary of the robot's health. |

{% comment %} TODO: add the Checks and Setup tabs once they are final. {% endcomment %}

## Drive

> **Put the robot on the floor** on a flat surface. Never drive it on a table.
{: .danger}

1. Click once on the dashboard page so it receives your keys.
2. Set **Speed** low (about 40 % or less) for your first drive.
3. **Hold** an arrow button, or hold <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or the arrow keys on your keyboard.
4. Let go to stop. The robot stops by itself when you let go. <kbd>Space</kbd> or the red **STOP** button also stops it.
{: .steps}

| Button or key | Moves the robot |
|---|---|
| Up arrow, <kbd>W</kbd> | Forward |
| Down arrow, <kbd>S</kbd> | Backward |
| Left / right arrow, <kbd>A</kbd> / <kbd>D</kbd> | Turn left / turn right |
| Top corner buttons | Forward while turning left / right |
| **STOP**, <kbd>Space</kbd> | Stop |

**It worked if** the robot moves while you hold a key and stops when you let go. The **m/s** (forward speed) and **rad/s** (turning speed) numbers under the 3D view change while it moves.

## The 3D view

The left side shows the robot model with live data around it.

- **LiDAR**, **Path**, **Map**, **Camera**: turn each layer on or off.
- **Orbit**, **Behind**, **Top**: change where you look from.
- **Clear path**: erase the line the robot has driven.
- **LIDAR Hz**: how often the lidar sends a new scan. If it is 0, the lidar is not sending data.

{% include gallery.html dir="/assets/images/dashboard/" files="dashboard-top-view.jpg" captions="Top view: the yellow dots are lidar points on the walls around the robot" size="wide" %}

## Camera, battery and system

{% include gallery.html dir="/assets/images/dashboard/" files="dashboard-status.jpg" captions="Further down the right side: camera, battery and system cards" size="wide" %}

| Card | What it tells you |
|---|---|
| **Camera** | The live picture. **Save picture** saves the current frame as an image. |
| **Battery** | Battery voltage, about how full it is, and a graph of the last few minutes. Charge the battery when it gets low. |
| **Wi-Fi** | Signal strength in dBm and the band (2.4 or 5 GHz). Closer to 0 is better: -40 is strong, -80 is weak. |
| **Temperature** | The Raspberry Pi temperature. The Pi slows itself down at 80 °C. |
| **CPU**, **Memory**, **Disk** | How busy the Pi is, and how full its memory and SD card are. |

The bottom of the page shows the image version, for example `MBot server image Build-11 2026-11-02`. Give this to course staff when you ask for help.

## If the dashboard does not open

- **Page does not load:** check that your laptop is on the same network as the robot, and that you typed `http://` and the IP from the robot's screen.
- **Page loads but shows no data:** run [`mbot doctor`]({{ site.baseurl }}/docs/guides/mbot-doctor/) on the robot. It shows which part is not running.
- More fixes: [Classic help]({{ site.baseurl }}/docs/help/classic/).
