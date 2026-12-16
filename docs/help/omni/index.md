---
title: MBot Omni help
eyebrow: Help · MBot Omni
summary: "Fixes for the MBot Omni headless setup (Ubuntu 24.04, ROS 2 Jazzy). Find your problem in the table."
---

> **Run `mbot doctor` first.** In a terminal on the robot, run `mbot doctor`. It checks the Pi, network, control board, lidar, camera and screen, and shows which part needs attention. See [Check-up with mbot doctor]({{ site.baseurl }}/docs/guides/mbot-doctor/).
{: .tip}

## Find your problem

| What you see | Go to |
|---|---|
| Wheels do not turn at all | [My robot is not driving](#not-driving) |
| Robot drives in a curve, or turns when it should drive straight | [My robot drives crooked](#crooked) |
| "No accessible RP-series devices in BOOTSEL mode were found" | [I can't flash the control board](#cant-flash) |
| Driving works, then stops, then works again | [The control board keeps disconnecting](#disconnecting) |
| Robot is not on Wi-Fi, no IP on the screen, or SSH does not connect | [Network problems](#network) |
| "package 'sllidar_ros2' not found", or no lidar in Foxglove | [The lidar does not start](#lidar) |
| Something on the robot does not respond | [Check a service](#check-a-service) |
| The dashboard at `http://<robot-ip>` does not open | [Robot dashboard: if it does not open]({{ site.baseurl }}/docs/guides/dashboard/#if-the-dashboard-does-not-open) |

<a id="not-driving"></a>
## My robot is not driving

The wheels do not turn when you drive from the dashboard or with `teleop_twist_keyboard`.

1. **Did you flash the firmware?** The robot only drives after [calibrate and flash]({{ site.baseurl }}/docs/omni/software/calibrate/). The flash must finish **with no errors**.
2. **Did the calibration work?** Run `ros2 param get /mbot_control_node calibration_ok`. If it prints `False`, the motors stay off: calibrate again, then flash the firmware again.
3. **Is the control board talking to ROS 2?** Run `ros2 topic list`. You should see `/odom`, `/imu`, `/encoders` and `/motor_vel`. If they are missing, check the [micro-ROS agent service](#check-a-service) and that `/dev/mbot_microros` exists (`ls /dev/mbot_*`).
4. **Are the cables in?** You need both:
   - a USB cable from the Raspberry Pi (USB-A) to the Pico on the control board (USB-C)
   - the power cable from the battery to the control board barrel jack
5. **Is the battery on and charged?**
6. **Is the terminal or page selected?** `teleop_twist_keyboard` only reads keys while its terminal is selected, and the dashboard only while its page is selected. Click inside it.
{: .steps}

> **Still not driving?** You may need a new USB cable or a new Pico. See [Check the control board]({{ site.baseurl }}/docs/help/omni/hardware/#control-board).
{: .tip}

<a id="crooked"></a>
## My robot drives crooked

The robot will not drive perfectly straight. First check that the calibration file and the firmware match your [wheel size and encoder]({{ site.baseurl }}/docs/omni/software/calibrate/#1-find-your-files). Small drift is usually tuning (PID gains), which your course covers. If it curves a lot, or one wheel is much faster or slower, see [Omni hardware problems]({{ site.baseurl }}/docs/help/omni/hardware/). The most common causes are a loose motor, a wheel rubbing on a screw, loose omni wheel screws, or a bad encoder.

{% include help/cant-flash.md %}

<a id="disconnecting"></a>
## The control board keeps disconnecting

This is for problems that **come and go**: sometimes you can drive, sometimes not.

**Most likely cause: a low or old battery.** Swap in a fully charged battery. If the battery is several years old, replace it.

**To confirm it:** run `ros2 topic hz /odom` while the problem happens. If the rate drops to nothing, the board is dropping out. `sudo journalctl -u mbot-microros-agent -f` shows the agent losing and finding the board.

<a id="network"></a>
## Network problems

| What you see | Try this |
|---|---|
| No IP on the robot's screen | The robot is not on Wi-Fi. Join its hotspot `<robot-name>-AP` and run [`sudo mwireless-setup`]({{ site.baseurl }}/docs/omni/software/wifi/) again. |
| The hotspot does not appear | Wait a few minutes. Check with your phone. Restart the robot. |
| SSH or VS Code cannot connect | Your laptop and the robot must be on the **same** network. MWireless and MGuest are different networks. |
| It worked yesterday, not today | The IP may have changed. Check the screen again. |
| MWireless stopped working after a password change | Run `sudo mwireless-setup` again with the new password. |

```bash
sudo mwireless-setup --status     # is it set up and connected?
sudo mwireless-setup --diagnose   # what went wrong
```

**Wrong password:** the tool tries only once, so your UM account is not locked. It then turns the hotspot back on. Join it, connect with `ssh {{ site.data.mbot.user }}@{{ site.data.mbot.hotspot_ip }}`, and run `sudo mwireless-setup` again. If you need help, send the `--diagnose` output to course staff.

<a id="lidar"></a>
## The lidar does not start

The lidar driver and the Omni robot model start with `ros2 launch mbot_omni bringup.launch.py`.

| What you see | Try this |
|---|---|
| `package 'sllidar_ros2' not found` | The lidar driver comes from your course workspace `~/mbot_ws`. Build it as your course tells you, then run `source ~/mbot_ws/install/local_setup.bash`. |
| `SL_RESULT_OPERATION_TIMEOUT` | The bringup is already running in another terminal. Run it in one terminal only. |
| Foxglove shows no scan or no robot | The scan and the model only show while the bringup runs. In the **3D** panel, turn on `/scan` and `/robot_description`. |
| The lidar does not spin | Check its USB cable. `ls /dev/ttyUSB0` should show the lidar. |

<a id="check-a-service"></a>
## Check a service

The Omni runs three MBot background services. If something does not respond, check the matching one.

{% include services-table.html robot="omni" %}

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
