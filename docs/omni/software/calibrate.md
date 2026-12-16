---
title: Calibrate and flash
summary: "Pick the firmware files for your wheels, calibrate the motors, then load the firmware. You need the robot on the floor for this."
---

Every robot is a little different. **Calibration** measures your motors and saves the numbers on the control board. Then you load the **firmware**, the program the board runs every day. On the MBot Omni, the firmware is ROS 2 (micro-ROS) firmware. It is already on the robot, so you do not build it.

All commands on this page run in the **VS Code terminal connected to the robot**.

## 1. Find your files

The files are in `/opt/mbot/firmware/omni` on the robot. There is one calibration file and one firmware file for each wheel size and encoder.

1. **Wheel size.** Match your wheel to a picture below: **96 mm** or **101 mm**.
2. **Encoder.** Most Omnis have the **48** resolution encoder. Some older motors have a **20** resolution encoder. Not sure? Ask course staff.
{: .steps}

{% include encoder-help.html %}

Then pick your row:

| Encoder | Wheel | Calibration file | Firmware |
|---|---|---|---|
| 48 | 96 mm | `mbot_calibrate_omni_v1.2.0_enc48_w96mm.uf2` | `mbot_omni_ros_v1.1.6_enc48_w96mm.uf2` |
| 48 | 101 mm | `mbot_calibrate_omni_v1.2.0_enc48_w101mm.uf2` | `mbot_omni_ros_v1.1.6_enc48_w101mm.uf2` |
| 20 | 96 mm | `mbot_calibrate_omni_v1.2.0_enc20_w96mm.uf2` | `mbot_omni_ros_v1.1.6_enc20_w96mm.uf2` |
| 20 | 101 mm | `mbot_calibrate_omni_v1.2.0_enc20_w101mm.uf2` | `mbot_omni_ros_v1.1.6_enc20_w101mm.uf2` |

> **Use both files from the same row.** If they do not match your robot, it turns when it should drive straight. This page uses `enc48_w96mm`; change it to yours.
{: .note}

## 2. Calibrate

> **Put the robot on the floor**, with at least 2 feet of clear space around it. It drives around during calibration. Never calibrate on a table. Use a hard floor if you can: omni wheels slip on carpet.
{: .danger}

```bash
cd /opt/mbot/firmware/omni
sudo mbot-upload-firmware flash mbot_calibrate_omni_v1.2.0_enc48_w96mm.uf2
```

The Pico restarts by itself and starts calibrating. The robot turns each wheel and spins on the spot. **Do not touch it** until it stops.

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/Fl2M0zanTJc?autoplay=1&mute=1&loop=1&playlist=Fl2M0zanTJc&playsinline=1&rel=0" title="MBot Omni calibration" loading="lazy" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

> **The command asks you to press the buttons?** Put the board in flashing mode: hold **RST** and **BOOTSEL**, let go of RST, then BOOTSEL. The command waits for it and goes on by itself.
{: .tip}

> **Error: "No accessible RP-series devices in BOOTSEL mode were found"**
>
> The board was not in flashing mode. Do the button steps, then run the command again. Still failing? See [I can't flash the control board]({{ site.baseurl }}/docs/help/omni/#cant-flash).
{: .warn}

## 3. Flash the firmware

The calibration numbers are now saved on the Pico. Load the everyday firmware from the same row:

```bash
sudo mbot-upload-firmware flash mbot_omni_ros_v1.1.6_enc48_w96mm.uf2
```

> **You only do this once.** The firmware stays on the Pico, even when the robot is off. Each time the robot starts, the firmware runs and the micro-ROS agent connects it to ROS 2 by itself. You do not flash again after a restart.
{: .note}

## 4. Check it worked

```bash
ros2 param get /mbot_control_node calibration_ok
ros2 topic hz /odom
```

- The first command should print `Boolean value is: True`.
- The second should show about **30 Hz**. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> to quit.
{: .steps}

> **`calibration_ok` is False?** The motors stay off. Calibrate again with the file from your row, then flash the firmware again.
{: .warn}

> **"Node not found"?** The firmware is not talking to the Pi. Run `mbot doctor` and follow what it says about the Pico.
{: .tip}

> **When to calibrate and flash again:** only after you change a motor, a wheel or the control board, or when the firmware changes. After you run a motor or encoder test, flash the firmware again.
{: .tip}
