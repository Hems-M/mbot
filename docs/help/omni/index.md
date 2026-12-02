---
title: MBot Omni help
eyebrow: Help · MBot Omni
summary: "Fixes for the MBot Omni desktop setup (Raspberry Pi OS, LCM software). Find your problem in the table."
---

## Find your problem

| What you see | Go to |
|---|---|
| Wheels do not turn at all | [My robot is not driving](#not-driving) |
| Robot drives in a curve or wobbles | [My robot drives crooked](#crooked) |
| "No accessible RP2040 devices in BOOTSEL mode were found" | [I can't flash the control board](#cant-flash) |
| Driving or odometry works, then stops, then works again | [The control board keeps disconnecting](#disconnecting) |
| Robot is not on Wi-Fi, or shows no IP | [Network problems](#network) |
| Map is not made, or localization switches off | [Mapping is not working](#mapping) |
| Something on the robot does not respond | [Check a service](#check-a-service) |

<a id="not-driving"></a>
## My robot is not driving

The wheels do not turn when you [drive with the web app]({{ site.baseurl }}/docs/guides/drive/).

1. **Did you flash the firmware?** The robot only drives after [calibrate and flash]({{ site.baseurl }}/docs/omni/software/calibrate/). The flash must finish **with no errors**.
2. **Are the cables in?** You need both:
   - a USB cable from the Raspberry Pi (USB-A) to the Pico on the control board (USB-C)
   - the power cable from the battery to the control board barrel jack
3. **Is the battery on and charged?**
{: .steps}

> **Still not driving?** Check that `/dev/mbot_tty` exists (`ls /dev/mbot_tty`), and check `mbot-lcm-serial.service` for errors (see [Check a service](#check-a-service)). You may need a new USB cable or a new Pico. See [Check the control board]({{ site.baseurl }}/docs/help/omni/hardware/#control-board).
{: .tip}

<a id="crooked"></a>
## My robot drives crooked

The robot will not drive perfectly straight, but it should be close. If it curves a lot or one wheel is much faster or slower, see [Omni hardware problems]({{ site.baseurl }}/docs/help/omni/hardware/). The most common causes are a loose motor, a wheel rubbing on a screw, loose omni wheel screws, or a bad encoder.

{% include help/cant-flash.md %}

<a id="disconnecting"></a>
## The control board keeps disconnecting

This is for problems that **come and go**: sometimes you can drive, sometimes not.

**Signs:** odometry stops now and then, the robot sometimes ignores drive commands, or it keeps driving at the last speed and you cannot stop it.

**Most likely cause: a low or old battery.** Swap in a fully charged battery. If the battery is several years old, replace it.

**To confirm it:** watch the control board channels (IMU, encoders, odometry) with `mbot lcm-spy`. If they stop updating while the problem happens, the board is dropping out.

<a id="network"></a>
## Network problems

| What you see | Try this |
|---|---|
| No IP on the robot's screen | The robot is not on Wi-Fi. Join its hotspot `<robot-name>-AP` and [run the JoinNow script]({{ site.baseurl }}/docs/omni/software/wifi/) again in NoMachine. |
| I do not know the IP | [Find your robot's IP]({{ site.baseurl }}/docs/guides/find-ip/), including `ip_out.txt` on the SD card |
| The hotspot does not appear | Wait a few minutes. Check with your phone. Restart the robot. |
| SSH, VS Code or NoMachine cannot connect | Laptop and robot must be on the **same** network. MWireless and MGuest are different networks. |
| MWireless stopped working after a password change | Run the JoinNow script again, or fix it with a monitor and keyboard. |

The network service writes extra logs to `/var/log/mbot/`:

```bash
mbot service log mbot-start-network.service   # joins Wi-Fi or starts the hotspot
```

<a id="mapping"></a>
## Mapping is not working

Localization switches on and then straight off again, or no map is made. Check in this order:

1. **Is the lidar plugged in and spinning?** Mapping needs the lidar.
2. **Can you drive the robot?** If not, odometry is probably not working either, and mapping needs it. Fix driving first.
3. **Restart the robot.** This fixes a program that got stuck.
4. **Check the services** (below), especially `mbot-slam.service` and `mbot-rplidar-driver.service`.
5. **Check the data.** Run `mbot lcm-spy`. Do you see lidar and odometry channels coming in?
{: .steps}

<a id="check-a-service"></a>
## Check a service

The Omni runs its software as background services:

{% include services-table.html robot="omni" %}

```bash
mbot service status                          # all MBot services
mbot service status mbot-lcm-serial.service  # one service
mbot service log mbot-lcm-serial.service     # its log
```

| You see | It means |
|---|---|
| `active (running)` | The service is running. Good. |
| `inactive (dead)` or `failed` | The service stopped. Read the log for the reason. |
| `active (exited)`, or `inactive` with `status=0/SUCCESS` | Normal for network services. They run once at start, then finish. |

## Watch the live data

The Omni programs send data on named LCM **channels** (for example `MBOT_ODOMETRY`). If a channel is missing, the program that sends it is the one with the problem.

| Way | How |
|---|---|
| Terminal | `mbot lcm-spy` ([guide]({{ site.baseurl }}/docs/guides/cli-tools/#mbot-lcm-spy)) |
| Browser | `http://<robot-ip>/spy`, if the LCM monitor is installed ([install it](https://github.com/mbot-project/mbot_lcm_monitor/?tab=readme-ov-file#installing-from-the-latest-release-recommended)) |
| Desktop window | `lcm-spy` in a terminal inside NoMachine |

{% include gallery.html dir="/assets/images/debug/" files="lcm-spy.png,lcm-spy-details.png" captions="Desktop lcm-spy: list of channels|Double click a channel to see its data" size="md" %}

> **Desktop lcm-spy shows no message types?** Your `CLASSPATH` is probably not set. See the [mbot_lcm_base](https://github.com/mbot-project/mbot_lcm_base) README.
{: .tip}

{% include help/still-stuck.md %}
