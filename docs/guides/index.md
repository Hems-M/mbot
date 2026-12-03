---
title: Guides
summary: "Short guides for things you do often, after your robot is set up. They work for both robots unless a guide says otherwise."
toc: false
redirect_from:
  - /docs/tutorials/
  - /docs/tutorials/micropython/
---

## Both robots

<div class="cards">
  <a class="card" href="{{ '/docs/guides/software-features/' | relative_url }}"><span class="card-icon">{% include icon.html name="list" %}</span><span class="card-title">What is on the robot</span><p class="card-text">Every tool for each robot, what it does and when to use it.</p></a>
  <a class="card" href="{{ '/docs/guides/find-ip/' | relative_url }}"><span class="card-icon">{% include icon.html name="wifi" %}</span><span class="card-title">Find your robot's IP</span><p class="card-text">The screen, the hotspot address, or the SD card.</p></a>
  <a class="card" href="{{ '/docs/guides/wifi/' | relative_url }}"><span class="card-icon">{% include icon.html name="wifi" %}</span><span class="card-title">Wi-Fi and hotspot</span><p class="card-text">MWireless, home Wi-Fi, or the robot's own hotspot.</p></a>
  <a class="card" href="{{ '/docs/guides/vscode/' | relative_url }}"><span class="card-icon">{% include icon.html name="terminal" %}</span><span class="card-title">Connect with VS Code</span><p class="card-text">Your main way to work on the robot.</p></a>
  <a class="card" href="{{ '/docs/guides/firmware/' | relative_url }}"><span class="card-icon">{% include icon.html name="chip" %}</span><span class="card-title">Flash firmware</span><p class="card-text">Build (Classic) or download (Omni) and flash firmware or tests.</p></a>
  <a class="card" href="{{ '/docs/guides/control-board/' | relative_url }}"><span class="card-icon">{% include icon.html name="chip" %}</span><span class="card-title">The control board</span><p class="card-text">Pinout and schematic.</p></a>
</div>

## MBot Classic (ROS 2)

<div class="cards">
  <a class="card" href="{{ '/docs/guides/dashboard/' | relative_url }}"><span class="card-icon">{% include icon.html name="robot" %}</span><span class="card-title">Robot dashboard</span><p class="card-text">Drive, lidar, camera and battery in your browser.</p></a>
  <a class="card" href="{{ '/docs/guides/mbot-doctor/' | relative_url }}"><span class="card-icon">{% include icon.html name="tool" %}</span><span class="card-title">Check-up with mbot doctor</span><p class="card-text">One command checks the whole robot.</p></a>
  <a class="card" href="{{ '/docs/guides/ros2-tools/' | relative_url }}"><span class="card-icon">{% include icon.html name="terminal" %}</span><span class="card-title">ROS 2 tools</span><p class="card-text">Topics, keyboard driving, Foxglove, lidar power and more.</p></a>
</div>

## MBot Omni (LCM software)

These guides use the LCM software on the Omni. They do not apply to the MBot Classic.

<div class="cards">
  <a class="card" href="{{ '/docs/guides/nomachine/' | relative_url }}"><span class="card-icon">{% include icon.html name="monitor" %}</span><span class="card-title">Connect with NoMachine</span><p class="card-text">See the Omni's screen on your laptop.</p></a>
  <a class="card" href="{{ '/docs/guides/drive/' | relative_url }}"><span class="card-icon">{% include icon.html name="robot" %}</span><span class="card-title">Drive with the web app</span><p class="card-text">Keyboard driving from your browser.</p></a>
  <a class="card" href="{{ '/docs/guides/bridge-api/' | relative_url }}"><span class="card-icon">{% include icon.html name="terminal" %}</span><span class="card-title">MBot Bridge API</span><p class="card-text">Program the Omni in Python or C++.</p></a>
  <a class="card" href="{{ '/docs/guides/mapping/' | relative_url }}"><span class="card-icon">{% include icon.html name="robot" %}</span><span class="card-title">Mapping and localization</span><p class="card-text">Build a map of the room with SLAM.</p></a>
  <a class="card" href="{{ '/docs/guides/cli-tools/' | relative_url }}"><span class="card-icon">{% include icon.html name="terminal" %}</span><span class="card-title">Command line tools</span><p class="card-text">Check services and watch live LCM data.</p></a>
  <a class="card" href="{{ '/docs/guides/new-image/' | relative_url }}"><span class="card-icon">{% include icon.html name="tool" %}</span><span class="card-title">Build a new image</span><p class="card-text">Advanced: install the LCM software yourself.</p></a>
</div>
