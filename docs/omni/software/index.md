---
title: MBot Omni software
eyebrow: MBot Omni · Headless setup
summary: "Set up the MBot Omni from your laptop: a terminal over SSH, VS Code, and the robot dashboard in your browser."
---

## How you work with the robot

The MBot Omni runs Ubuntu 24.04 with ROS 2 Jazzy, the same as the MBot Classic. You use it from your laptop:

- a **terminal** on the robot over SSH, for commands
- **VS Code** on your laptop, connected to the robot, for code
- a **web browser**, for the [robot dashboard]({{ site.baseurl }}/docs/guides/dashboard/) (drive, lidar, camera, battery) and for Foxglove

> **Have an MBot Classic?** Follow the [Classic software setup]({{ site.baseurl }}/docs/classic/software/) instead.
{: .tip}

## The steps

<ul class="path-list">
  <li><a href="{{ '/docs/omni/software/flash-sd-card/' | relative_url }}"><span class="path-num">1</span><span><span class="path-title">Flash the SD card</span><span class="path-text">Copy the MBot Omni image onto the card.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/configure/' | relative_url }}"><span class="path-num">2</span><span><span class="path-title">Edit the config file</span><span class="path-text">Set the robot's name and Wi-Fi.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/first-boot/' | relative_url }}"><span class="path-num">3</span><span><span class="path-title">Turn on and connect</span><span class="path-text">Join the robot's hotspot and open a terminal on it.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/wifi/' | relative_url }}"><span class="path-num">4</span><span><span class="path-title">Join Wi-Fi</span><span class="path-text">One command connects the robot to MWireless.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/vscode/' | relative_url }}"><span class="path-num">5</span><span><span class="path-title">Connect with VS Code</span><span class="path-text">Open the robot's files and terminal on your laptop.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/calibrate/' | relative_url }}"><span class="path-num">6</span><span><span class="path-title">Calibrate and flash</span><span class="path-text">Pick the files for your wheels, calibrate, and load the firmware.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/drive/' | relative_url }}"><span class="path-num">7</span><span><span class="path-title">Test drive</span><span class="path-text">Check with mbot doctor, then drive from the dashboard.</span></span>{% include icon.html name="arrow-right" %}</a></li>
</ul>

## How the robot gets online

This is what happens in steps 3 and 4:

1. The robot starts and looks for a Wi-Fi network it knows.
2. It finds none, so it makes its **own Wi-Fi hotspot**, called `<robot-name>-AP`.
3. You join that hotspot from your laptop and open a terminal on the robot with SSH.
4. You run `sudo mwireless-setup` and type your UM login once.
5. The robot joins **MWireless**, shows its new IP address on its screen, and remembers the login for next time.
{: .steps}

From then on, the robot joins MWireless by itself every time it starts.

## What is on the robot

The tools you will use on the Omni, what each one does, and when to use it.

{% include features-table.html robot="omni" %}

The full list, including the Classic tools, is on [What is on the robot]({{ site.baseurl }}/docs/guides/software-features/).

> **Students:** your course may give you a ready image or extra steps. Check with course staff before you start.
{: .tip}
