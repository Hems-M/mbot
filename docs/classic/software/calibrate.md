---
title: Calibrate and flash
summary: "Build the firmware on the robot, calibrate the motors, then load the firmware. You need the robot on the floor for this."
redirect_from:
  - /docs/setup/03-calibration/
---

Every robot is a little different. **Calibration** measures your motors and saves the numbers on the control board. Then you load the **firmware**, the program the board runs every day. On the MBot Classic, the firmware is the ROS 2 firmware from [mbot_firmware_ros](https://github.com/mbot-project/mbot_firmware_ros). You build it on the robot, then flash it from the same terminal.

All commands on this page run in the **VS Code terminal connected to the robot**.

## 1. Build the firmware

```bash
cd ~
git clone https://github.com/mbot-project/mbot_firmware_ros.git
cd ~/mbot_firmware_ros
mkdir build
cd build
cmake ..
make
```

> **Students:** if your course gives you its own copy (fork) of `mbot_firmware_ros`, clone that one instead.
{: .tip}

When it finishes, the `~/mbot_firmware_ros/build` folder has the files you need:

| File | What it is |
|---|---|
| `mbot_calibrate_classic.uf2` | Calibration program |
| `mbot_classic_ros.uf2` | The everyday ROS 2 firmware |
| `mbot_classic_motor_test.uf2` | Motor test, for [Classic help]({{ site.baseurl }}/docs/help/classic/hardware/#motor-test) |
| `mbot_encoder_test.uf2` | Encoder test, for [Classic help]({{ site.baseurl }}/docs/help/classic/hardware/#encoder-test) |

The firmware is set up for the **48 resolution** encoder that every MBot uses.

## 2. Calibrate

> **Put the robot on the floor** with at least 2 feet of clear space around it. It drives around during calibration. Never calibrate on a table. Use the same kind of floor you will use in class if you can.
{: .danger}

### Put the board in flashing mode

{% include steps/bootsel.md %}

### Flash the calibration file

```bash
cd ~/mbot_firmware_ros/build
sudo mbot-upload-firmware flash mbot_calibrate_classic.uf2
```

The Pico restarts by itself and starts calibrating. **Do not touch the robot** until it stops. This is what a good calibration looks like:

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/iIghZzf8ZQY?autoplay=1&mute=1&loop=1&playlist=iIghZzf8ZQY&playsinline=1&rel=0" title="MBot Classic calibration" loading="lazy" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

> **Error: "No accessible RP-series devices in BOOTSEL mode were found"**
>
> The board was not in flashing mode. Do the button steps again, then run the command again. Still failing? See [I can't flash the control board]({{ site.baseurl }}/docs/help/classic/#cant-flash).
{: .warn}

## 3. Flash the firmware

The calibration numbers are now saved on the Pico. Load the everyday firmware:

1. Put the board in **flashing mode** again (hold RST and BOOTSEL, let go of RST, then BOOTSEL).
2. Run:
   ```bash
   sudo mbot-upload-firmware flash mbot_classic_ros.uf2
   ```
{: .steps}

> **You only do this once.** The firmware stays on the Pico, even when the robot is off. Each time the robot starts, the firmware runs and the micro-ROS agent connects it to ROS 2 by itself. You do not flash again after a restart.
{: .note}

## 4. Check it worked

The Pico prints a status table you can read with **minicom**, a serial monitor:

```bash
sudo minicom -D /dev/mbot_debug -b 115200
```

You should see a table with encoder counts and motor speeds. Turn a wheel by hand and its encoder count changes.

> **Left and right signs differ.** When both wheels roll forward, the left values (`ENC L`, `MOT L`) go up and the right values (`ENC R`, `MOT R`) go negative. That is normal: each wheel's axis points outward, so forward on the right wheel is a negative turn.
{: .note}

To quit minicom, press <kbd>Ctrl</kbd>+<kbd>A</kbd>, then <kbd>X</kbd>, then <kbd>Enter</kbd>.

> **When to calibrate and flash again:** only after you change a motor, a wheel or the control board, or when the firmware code changes. After you run a motor or encoder test, flash `mbot_classic_ros.uf2` again.
{: .tip}
