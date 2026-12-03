---
title: Check-up with mbot doctor (Classic)
summary: "One command checks the whole robot: the Pi, Wi-Fi, control board, lidar, camera and screen. Run it first whenever something is not working."
---

> **MBot Classic headless image.** The recording on this page is from image Build-11 (2026-11-02). On the Omni, use the [command line tools]({{ site.baseurl }}/docs/guides/cli-tools/) instead.
{: .note}

## Run it

In a terminal on the robot (SSH or the VS Code terminal), run:

```bash
mbot doctor
```

It takes a few seconds. First it shows **Checking your MBot** and works through seven checks:

1. Raspberry Pi 5
2. USB devices
3. System services
4. OLED screen
5. Camera
6. Network and clock
7. Robot data (ROS)

Then it shows the report.

{% include clip.html file="mbot-doctor.mp4" poster="mbot-doctor.jpg" caption="mbot doctor on a working robot. The IP address is blurred." %}

## Read the report

The top line is the summary, for example **ALL GOOD**, then how many checks are **good**, **to look at** and **to fix**. The green tags (PI 5, NETWORK, PICO, BOARD, LIDAR, CAMERA, OLED, RUNNING) show each area at a glance.

| Mark | Meaning |
|---|---|
| ✓ | Good. |
| ○ | Not running or not tested right now. This is not an error. For example, the lidar driver shows ○ until you start a program that uses the lidar. |
| Counted under **to look at** or **to fix** | Something needs your attention. Read the line, then use the keys below. |

The report has one section for each part of the robot:

| Section | What it checks |
|---|---|
| **Raspberry Pi 5** | Power supply, temperature, fan, memory, disk, clock, failed services, uptime. |
| **Network** | IP address, Wi-Fi name and signal, internet, robot name. |
| **Pico (control board brain)** | The USB link, the debug port `/dev/mbot_debug`, the micro-ROS agent, and whether firmware data is arriving. |
| **Control board** | Battery voltage, and how often encoders, odometry and the IMU update. |
| **LiDAR** | The lidar USB connection and its driver. |
| **Camera** | Whether the camera is found and whether ROS images are running. |
| **OLED screen** | The screen on the robot and its service. |
| **Running now** | Foxglove bridge, bringup, the ROS nodes that are running, and the [dashboard]({{ site.baseurl }}/docs/guides/dashboard/) address. |

## Keys

The bottom line lists the keys you can press while the report is open:

| Key | Does |
|---|---|
| <kbd>e</kbd> | explain |
| <kbd>f</kbd> | fix |
| <kbd>t</kbd> | tests |
| <kbd>r</kbd> | report |
| <kbd>a</kbd> | again (check again) |
| <kbd>q</kbd> | quit |

Use the arrow keys or <kbd>Space</kbd> to scroll when the report is longer than your window. When you quit, it prints a one-line summary, for example `mbot doctor: All good`.

## When to run it

- Before you ask course staff for help. Tell them what it shows.
- When the robot does not drive, the dashboard shows no data, or a ROS 2 topic is missing.
- After you change a cable, the battery or the firmware.

More fixes: [Classic help]({{ site.baseurl }}/docs/help/classic/).
