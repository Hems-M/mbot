---
title: What is on the robot
summary: "Every tool on the MBot, in one place: what it does and when to use it. The Classic and the Omni run different software, so each has its own list."
---

## The two setups side by side

{% include compare-table.html %}

## MBot Classic (headless setup)

{% include features-table.html robot="classic" %}

### Background services

These programs start by themselves when the robot turns on. If something stops working, check its service with `systemctl status <name>`. See [Classic help]({{ site.baseurl }}/docs/help/classic/#check-a-service).

{% include services-table.html robot="classic" %}

## MBot Omni (desktop setup)

{% include features-table.html robot="omni" %}

### Background services

These programs start by themselves when the robot turns on. If something stops working, check its service with `mbot service status`. See [Omni help]({{ site.baseurl }}/docs/help/omni/#check-a-service).

{% include services-table.html robot="omni" %}

## Which tool do I use?

| I want to... | MBot Classic | MBot Omni |
|---|---|---|
| Type commands on the robot | SSH, or the terminal in VS Code | SSH, or the terminal in VS Code |
| Write and run code | VS Code Remote-SSH | VS Code Remote-SSH |
| Get the robot on campus Wi-Fi | `sudo mwireless-setup` | SecureW2 JoinNow in NoMachine |
| Change the robot name or home Wi-Fi | `mbot_config.txt` on the SD card | `mbot_config.txt` on the SD card |
| Check the robot quickly works | `mbot doctor`, then drive from the robot dashboard | The MBot web app |
| See sensor data | The robot dashboard, Foxglove, `ros2 topic echo` | `mbot lcm-spy`, the web app |
| Find out what is wrong | `mbot doctor` | `mbot service status` |
| See if a background program is running | `systemctl status <name>` | `mbot service status` |
| Load firmware | `sudo mbot-upload-firmware flash <file>.uf2` | `sudo mbot-upload-firmware flash <file>.uf2` |
| Get help from course staff | Run `mbot doctor` and tell them what it shows. Save `sudo journalctl -b` to a file and send it | Save `sudo journalctl -b` to a file and send it |
