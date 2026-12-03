Every robot is a little different. **Calibration** measures your motors and saves the numbers on the control board. Then you load the **firmware**, the program the board runs every day. You do both from the terminal on the robot.

## 1. Get the firmware files

Every MBot uses the **48 resolution** encoder, so you only need to choose your wheel size. The picker finds the right files for you.

{% include firmware-picker.html %}

Download both files **onto the robot**. In the VS Code terminal (connected to the robot), run:

<pre class="code"><code data-fw-text="wget-main"># Choose your wheel size in the firmware picker first</code></pre>

{% include encoder-help.html %}

## 2. Calibrate

> **Put the robot on the floor**, with free space around it. It drives around during calibration. Never calibrate on a table. Use the same kind of floor you will use in class if you can.
{: .danger}

### Put the board in flashing mode

{% include steps/bootsel.md %}

### Flash the calibration file

<pre class="code"><code data-fw-text="flash-calib">sudo mbot-upload-firmware flash mbot_calibrate_omni_&lt;your-wheel&gt;.uf2</code></pre>

The Pico restarts by itself and starts calibrating. The robot spins on the spot, first one way and then the other. **Do not touch it** until it stops.

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/Fl2M0zanTJc?autoplay=1&mute=1&loop=1&playlist=Fl2M0zanTJc&playsinline=1&rel=0" title="MBot Omni calibration" loading="lazy" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

> **Error: "No accessible RP2040 devices in BOOTSEL mode were found"**
>
> The board was not in flashing mode. Do the button steps again, then run the command again. Still failing? See [I can't flash the control board]({{ site.baseurl }}/docs/help/omni/#cant-flash).
{: .warn}

## 3. Flash the firmware

The calibration numbers are now saved on the Pico. Load the everyday firmware:

1. Put the board in **flashing mode** again (hold RST and BOOTSEL, let go of RST, then BOOTSEL).
2. Run:
{: .steps}

<pre class="code"><code data-fw-text="flash-main">sudo mbot-upload-firmware flash mbot_omni_&lt;your-wheel&gt;.uf2</code></pre>

**It worked if** the command finishes with no errors.

> **You only do this once.** The firmware stays on the Pico, even when the robot is off. Each time the robot starts, the firmware runs and the robot software connects to it by itself. You do not flash again after a restart.
{: .note}

> **When to calibrate and flash again:** only after you change a motor, a wheel or the control board, or when a new firmware version comes out. After you run a motor or encoder test, flash the everyday firmware again.
{: .tip}

> **Older firmware versions** are on the [firmware releases page]({{ site.data.mbot.firmware_releases }}).
{: .tip}
