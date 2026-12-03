---
title: Find your robot's IP
summary: "Your robot's IP address is how your laptop finds it on the network. Here is how to get it."
redirect_from:
  - /docs/tutorials/get-ip/
---

An IP address looks like four numbers with dots, for example `10.1.2.3`. You need it for SSH, VS Code, the robot dashboard and Foxglove (Classic), and the web app (Omni).

> **The IP can change.** Check it each time you start working.
{: .tip}

| Where you are | Get the IP from |
|---|---|
| On Wi-Fi (MWireless or home) | [The robot's screen](#from-the-screen). Easiest. |
| On the robot's hotspot | It is always `{{ site.data.mbot.hotspot_ip }}`. You can also use `<robot-name>.local`. |
| No screen, Omni only | [The SD card](#from-the-sd-card-omni) |

## From the screen

The OLED screen on the robot shows the IP address once the robot is on the network. It can take a minute or two after the robot starts.

{% include gallery.html dir="/assets/images/tutorials/" files="mbot-oled-ip.jpg" captions="The IP address on the robot's screen" size="md" %}

**Screen blank or no IP?** Classic: see [Classic help]({{ site.baseurl }}/docs/help/classic/#network). Omni: see [Omni help]({{ site.baseurl }}/docs/help/omni/#network).

## From the SD card (Omni)

The MBot Omni also writes its IP address to a file on the SD card. Use this only if the screen does not work. It is the slowest way.

1. Turn the robot on and wait 1 to 2 minutes for it to join Wi-Fi.
2. Shut it down (`sudo shutdown now` if you can, then switch it off).
3. Take out the SD card and put it in your laptop.
4. Open the file `ip_out.txt` on the card and write down the IP.
5. Put the card back and turn the robot on.
{: .steps}

## Fixed IP addresses

If your network allows it, you can give each robot a fixed (static) IP and connect by name. Many large networks, including **MWireless**, do not allow this.
