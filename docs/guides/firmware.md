---
title: Flash firmware
summary: "Load firmware or a test file onto the Pico on the control board. For first time setup, use the Calibrate and flash step for your robot instead."
redirect_from:
  - /docs/setup/firmware/
---

**Firmware** is the program that runs on the Pico, the small board on the MBot Control Board. Firmware files end in `.uf2`. Every MBot uses the **48 resolution** encoder.

> **Setting up a new robot?** Follow Calibrate and flash for the [Classic]({{ site.baseurl }}/docs/classic/software/calibrate/) or the [Omni]({{ site.baseurl }}/docs/omni/software/calibrate/). It does calibration and firmware in the right order.
{: .tip}

The two robots get their firmware from different places:

| | MBot Classic | MBot Omni |
|---|---|---|
| Firmware code | [mbot_firmware_ros](https://github.com/mbot-project/mbot_firmware_ros) (ROS 2) | [mbot_firmware]({{ site.data.mbot.firmware_releases }}) (LCM) |
| How you get the files | Build them on the robot | Download them |
| Calibration | `mbot_calibrate_classic.uf2` | `mbot_calibrate_omni_{{ site.data.mbot.firmware_version }}_enc48_w<wheel>mm.uf2` |
| Everyday firmware | `mbot_classic_ros.uf2` | `mbot_omni_{{ site.data.mbot.firmware_version }}_enc48_w<wheel>mm.uf2` |
| Motor test | `mbot_classic_motor_test.uf2` | `mbot_omni_motor_test.uf2` |
| Encoder test | `mbot_encoder_test.uf2` | `mbot_encoder_test.uf2` |
| Read the Pico output | `sudo minicom -D /dev/mbot_debug -b 115200` | `minicom -D /dev/mbot_tty` |

## 1. Get the file

### MBot Classic: build it

```bash
cd ~
git clone https://github.com/mbot-project/mbot_firmware_ros.git   # first time only
cd ~/mbot_firmware_ros
mkdir -p build && cd build
cmake ..
make
```

All the files in the table are now in `~/mbot_firmware_ros/build`.

### MBot Omni: download it

{% include firmware-picker.html %}

Or download onto the robot from the terminal:

<pre class="code"><code data-fw-text="wget-main"># Choose your wheel size in the firmware picker first</code></pre>
<pre class="code"><code data-fw-text="wget-tests">wget {{ site.data.mbot.firmware_releases }}/download/{{ site.data.mbot.firmware_version }}/mbot_encoder_test.uf2</code></pre>

All versions are on the [firmware releases page]({{ site.data.mbot.firmware_releases }}).

{% include encoder-help.html %}

## 2. Put the Pico in flashing mode

{% include steps/bootsel.md %}

## 3. Flash it

In a terminal on the robot, in the folder with the file, run:

```bash
sudo mbot-upload-firmware flash <file-name>.uf2
```

The Pico restarts by itself and runs the new program.

> **Error: "No accessible RP-series devices in BOOTSEL mode were found"**
>
> The Pico is not in flashing mode. Do the button steps again and run the command again. Still failing? See I can't flash the control board: [Classic]({{ site.baseurl }}/docs/help/classic/#cant-flash), [Omni]({{ site.baseurl }}/docs/help/omni/#cant-flash).
{: .warn}

> **No `mbot-upload-firmware` command?** It comes with the MBot system tools. Install them from [mbot_sys_utils](https://github.com/mbot-project/mbot_sys_utils).
{: .tip}

## Flash from a laptop instead

You can also copy the file by hand, from a laptop plugged into the Pico with USB, or from the robot desktop in NoMachine (Omni only).

1. Put the Pico in **flashing mode** (see above).
2. The Pico shows up as a USB drive.
3. Drag the `.uf2` file onto that drive.
4. The Pico restarts by itself and runs the new program.
{: .steps}

{% include gallery.html dir="/assets/images/setup/" files="pop-up-plug-in.png" captions="The Pico shows up as a USB drive" size="one" %}
