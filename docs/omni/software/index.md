---
title: MBot Omni software
eyebrow: MBot Omni · Desktop setup
summary: "Set up the MBot Omni: join Wi-Fi through the robot desktop in NoMachine, then write code with VS Code."
---

## How you work with the robot

The MBot Omni runs Raspberry Pi OS with the MBot LCM software. You use it from your laptop:

- **NoMachine**, to open the robot's screen on your laptop. You need it to join MWireless and for tools that open a window.
- **VS Code** on your laptop, connected to the robot, for code
- a **web browser**, for the [MBot web app]({{ site.baseurl }}/docs/guides/drive/) (drive and make maps)

> **Have an MBot Classic?** Follow the [Classic software setup]({{ site.baseurl }}/docs/classic/software/) instead.
{: .tip}

## The steps

<ul class="path-list">
  <li><a href="{{ '/docs/omni/software/flash-sd-card/' | relative_url }}"><span class="path-num">1</span><span><span class="path-title">Flash the SD card</span><span class="path-text">Copy the MBot Omni image onto the card.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/configure/' | relative_url }}"><span class="path-num">2</span><span><span class="path-title">Edit the config file</span><span class="path-text">Set the robot's name and Wi-Fi.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/first-boot/' | relative_url }}"><span class="path-num">3</span><span><span class="path-title">Turn on and connect</span><span class="path-text">Join the robot's hotspot and open its desktop in NoMachine.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/wifi/' | relative_url }}"><span class="path-num">4</span><span><span class="path-title">Join Wi-Fi</span><span class="path-text">Run the UM setup script on the robot desktop.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/vscode/' | relative_url }}"><span class="path-num">5</span><span><span class="path-title">Connect with VS Code</span><span class="path-text">Open the robot's files and terminal on your laptop.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/calibrate/' | relative_url }}"><span class="path-num">6</span><span><span class="path-title">Calibrate and flash</span><span class="path-text">Calibrate the motors and load the firmware.</span></span>{% include icon.html name="arrow-right" %}</a></li>
  <li><a href="{{ '/docs/omni/software/drive/' | relative_url }}"><span class="path-num">7</span><span><span class="path-title">Test drive</span><span class="path-text">Drive from your browser with the keyboard.</span></span>{% include icon.html name="arrow-right" %}</a></li>
</ul>

## What is on the robot

The tools you will use on the Omni, what each one does, and when to use it.

{% include features-table.html robot="omni" %}

> **Students:** your course may give you a ready image or extra steps. Check with course staff before you start.
{: .tip}
