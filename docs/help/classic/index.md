---
title: MBot Classic help
eyebrow: Help · MBot Classic
summary: "Fixes for the MBot Classic headless setup (Ubuntu 24.04, ROS 2 Jazzy). Find your problem in the table."
---

> **Run `mbot doctor` first.** In a terminal on the robot, run `mbot doctor`. It checks the Pi, network, control board, lidar, camera and screen, and shows which part needs attention. See [Check-up with mbot doctor]({{ site.baseurl }}/docs/guides/mbot-doctor/).
{: .tip}

## Find your problem

| What you see | Go to |
|---|---|
| Wheels do not turn at all | [My robot is not driving](#not-driving) |
| Robot drives in a curve or wobbles | [My robot drives crooked](#crooked) |
| "No accessible RP-series devices in BOOTSEL mode were found" | [I can't flash the control board](#cant-flash) |
| Driving works, then stops, then works again | [The control board keeps disconnecting](#disconnecting) |
| Robot is not on Wi-Fi, no IP on the screen, or SSH does not connect | [Network problems](#network) |
| Something on the robot does not respond | [Check a service](#check-a-service) |
| The dashboard at `http://<robot-ip>` does not open | [Robot dashboard: if it does not open]({{ site.baseurl }}/docs/guides/dashboard/#if-the-dashboard-does-not-open) |
| Pi does not start, red light flashing | [The Pi will not start]({{ site.baseurl }}/docs/help/classic/hardware/#pi-will-not-start) |

<a id="not-driving"></a>
## My robot is not driving

The wheels do not turn when you drive from the dashboard or with `teleop_twist_keyboard`.

1. **Did you flash the firmware?** The robot only drives after [calibrate and flash]({{ site.baseurl }}/docs/classic/software/calibrate/). The flash must finish **with no errors**.
2. **Is the control board talking to ROS 2?** Run `ros2 topic list`. You should see `/odom`, `/imu`, `/encoders` and `/motor_vel`. If they are missing, check the [micro-ROS agent service](#check-a-service) and that `/dev/mbot_microros` exists (`ls /dev/mbot_*`).
3. **Are the cables in?** You need both:
   - a USB cable from the Raspberry Pi (USB-A) to the Pico on the control board (USB-C)
   - the "Y" power cable from the battery to the control board barrel jack
4. **Is the battery on and charged?**
5. **Is the terminal or page selected?** `teleop_twist_keyboard` only reads keys while its terminal is selected, and the dashboard only while its page is selected. Click inside it.
{: .steps}

> **Still not driving?** Open `sudo minicom -D /dev/mbot_debug -b 115200`. If the status table does not appear, the firmware is not running: flash it again. You may need a new USB cable or a new Pico. See [Check the control board]({{ site.baseurl }}/docs/help/classic/hardware/#control-board).
{: .tip}

<a id="crooked"></a>
## My robot drives crooked

The robot will not drive perfectly straight. Small drift is usually tuning (PID gains), which your course covers. If it curves a lot, or one wheel is much faster or slower, see [Classic hardware problems]({{ site.baseurl }}/docs/help/classic/hardware/). The most common causes are a loose motor, a wheel rubbing on a screw, or a bad encoder.

{% include help/cant-flash.md %}

<a id="disconnecting"></a>
## The control board keeps disconnecting

This is for problems that **come and go**: sometimes you can drive, sometimes not.

**Most likely cause: a low or old battery.** The Raspberry Pi 5 uses more power, especially while the motors drive and the lidar spins. Swap in a fully charged battery. If the battery is several years old, replace it.

**To confirm it:** run `ros2 topic hz /odom` while the problem happens. If the rate drops to nothing, the board is dropping out. `sudo journalctl -u mbot-microros-agent -f` shows the agent losing and finding the board.

<a id="network"></a>
## Network problems

| What you see | Try this |
|---|---|
| No IP on the robot's screen | The robot is not on Wi-Fi. Join its hotspot `<robot-name>-AP` and run [`sudo mwireless-setup`]({{ site.baseurl }}/docs/classic/software/wifi/) again. |
| The hotspot does not appear | Wait a few minutes. Check with your phone. Restart the robot. |
| SSH or VS Code cannot connect | Your laptop and the robot must be on the **same** network. MWireless and MGuest are different networks. |
| It worked yesterday, not today | The IP may have changed. Check the screen again. |
| MWireless stopped working after a password change | Run `sudo mwireless-setup` again with the new password. |

```bash
sudo mwireless-setup --status     # is it set up and connected?
sudo mwireless-setup --diagnose   # what went wrong
```

**Wrong password:** the tool tries only once, so your UM account is not locked. It then turns the hotspot back on. Join it, connect with `ssh {{ site.data.mbot.user }}@{{ site.data.mbot.hotspot_ip }}`, and run `sudo mwireless-setup` again. If you need help, send the `--diagnose` output to course staff.

<a id="check-a-service"></a>
## Check a service

The Classic runs three MBot background services. If something does not respond, check the matching one.

{% include services-table.html robot="classic" %}

```bash
systemctl status mbot-microros-agent            # is it running? last messages
sudo journalctl -b -u mbot-microros-agent       # its full log since start
sudo systemctl restart mbot-microros-agent      # restart it
```

| You see | It means |
|---|---|
| `active (running)` | The service is running. Good. |
| `inactive (dead)` or `failed` | The service stopped. Read the log for the reason. |
| `active (exited)`, or `inactive` with `status=0/SUCCESS` | Normal for `mbot-start-network`. It runs once at start, then finishes. |

The micro-ROS agent starts by itself when the Pico is plugged in. If it is not running, unplug and replug the Pico USB cable, or restart the service.

{% include help/still-stuck.md %}
