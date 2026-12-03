{%- assign r = include.robot -%}
## Which problem?

| What you see | Most likely cause | Go to |
|---|---|---|
| One wheel too **slow**, robot curves | Loose motor, wheel rubbing, or bad motor | [Check the wheels and motors](#wheels-and-motors), then the [motor test](#motor-test) |
| One wheel too **fast**, robot curves | Encoder not counting | [Check the encoders](#encoders) |
| No wheel turns | Control board or cables | [Check the control board](#control-board) |
{%- if r == "classic" %}
| Pi does not start, red light flashes | Boot problem on the SD card | [The Pi will not start](#pi-will-not-start) |
{%- endif %}

> After you fix anything here, **calibrate again** ([steps]({{ site.baseurl }}/docs/{{ r }}/software/calibrate/)).
{: .tip}

### Why a fast wheel means a bad encoder

During calibration, the robot spins each wheel and reads its encoder. If the encoder does not count, calibration thinks the wheel is not moving and turns that motor up very high. The result is one wheel that is much too fast.
{%- if r == "omni" %}

<div class="video"><iframe src="https://www.youtube-nocookie.com/embed/4Az8Z5rkhyI?autoplay=1&mute=1&loop=1&playlist=4Az8Z5rkhyI&playsinline=1&rel=0" title="MBot Omni with a bad encoder: the back wheel spins too fast" loading="lazy" allow="autoplay; accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></div>

A good calibration spins the robot on the spot, first one way and then the other ([video](https://youtu.be/Fl2M0zanTJc)). Anything else points to a hardware problem.
{%- else %}

Compare your robot with the [good Classic calibration video]({{ site.baseurl }}/docs/classic/software/calibrate/#2-calibrate). Anything very different points to a hardware problem.
{%- endif %}

<a id="control-board"></a>
## Check the control board

1. **USB:** a cable from a Raspberry Pi USB port to the USB-C port on the Pico.
2. **Power:** the barrel cable from the battery to the control board.
3. **Try another USB cable**, then calibrate again.
{: .steps}

If the cable is good and you **cannot flash** the calibration file, **or** calibration does not spin the wheels, replace the control board. A new board needs calibrating and flashing.

<a id="wheels-and-motors"></a>
## Check the wheels and motors

> **Unplug the lidar USB cable** from the Raspberry Pi before you start.
{: .warn}

1. **Motor tight in its mount?** Motors can work loose. If one moves, take the wheel off and tighten the motor screws.
2. **Gap between wheel and screws?** The wheel hub must not touch the motor mount screws. If it does, loosen the hub, pull the wheel out a little, and tighten again.
3. **Motor cable wires in their housing?** A wire can slip out of the black connector. Push it back in. Check every motor.
{%- if r == "omni" %}
4. **Omni wheel screws tight?** Check the four screws that hold each pair of omni wheels together.
{%- endif %}
{: .steps}

{% if r == "omni" %}{% include gallery.html dir="/assets/images/hardware/debug/" files="loosemotor.gif,motorscrews.jpg,wheelspacing.png,loosewireharness.png,wheelscrews.jpg" captions="Loose motor|Motor screws|Leave a gap|Wire slipped out of the housing|Omni wheel screws" size="md" %}{% else %}{% include gallery.html dir="/assets/images/hardware/debug/" files="motorscrews.jpg,wheelspacing.png,loosewireharness.png" captions="Motor screws|Leave a gap|Wire slipped out of the housing" size="md" %}{% endif %}

<a id="motor-test"></a>
## Run the motor test

This test spins each motor back and forth, one at a time.

{% if r == "classic" -%}
1. The motor test is `mbot_classic_motor_test.uf2` in `~/mbot_firmware_ros/build` (see [Build the firmware]({{ site.baseurl }}/docs/classic/software/calibrate/#1-build-the-firmware)).
{%- else -%}
1. Download `mbot_omni_motor_test.uf2` from the [firmware guide]({{ site.baseurl }}/docs/guides/firmware/#mbot-omni-download-it).
{%- endif %}
2. Turn the robot **upside down**.
3. Put the Pico in flashing mode and flash the file: `sudo mbot-upload-firmware flash <file>.uf2`
4. Watch each wheel.
{: .steps}

{% if r == "omni" %}{% include gallery.html dir="/assets/images/hardware/debug/" files="mbotmotortest.gif" captions="The motor test: each wheel spins in turn" size="one" %}{% endif %}

**A motor does not spin?** Check its cable. If the cable is fine, replace the motor and run the test again. When you are done, flash the everyday firmware again.

<a id="encoders"></a>
## Check the encoders

If all motors spin but the robot still drives badly, an encoder may be faulty. Every MBot uses the **48 resolution** encoder.

### Look at the encoder

The encoder board on the back of a motor can bend, so the magnet rubs on the board. The board should be flat, with a small gap between the magnet and the board. Use pliers to gently pull the magnet away if needed.

{% include gallery.html dir="/assets/images/hardware/debug/" files="bentencoder.png" captions="A bent encoder: the magnet touches the board" size="md" %}

<a id="encoder-test"></a>
### Run the encoder test

{% if r == "classic" -%}
1. Flash `mbot_encoder_test.uf2` from `~/mbot_firmware_ros/build` (Pico in flashing mode first).
2. Turn the robot **upside down**, then open the serial monitor:
   ```bash
   sudo minicom -D /dev/mbot_debug -b 115200
   ```
{%- else -%}
1. Download `mbot_encoder_test.uf2` from the [firmware guide]({{ site.baseurl }}/docs/guides/firmware/#mbot-omni-download-it) and flash it (Pico in flashing mode first).
2. Turn the robot **upside down**, then open the serial monitor:
   ```bash
   minicom -D /dev/mbot_tty
   ```
{%- endif %}
3. Turn each wheel by hand, one at a time. Its count should go **up** one way and **down** the other way.
4. Quit minicom with <kbd>Ctrl</kbd>+<kbd>A</kbd>, then <kbd>X</kbd>.
{: .steps}

{% if r == "omni" %}{% include gallery.html dir="/assets/images/hardware/debug/" files="minicomencoder.png,minicomencodervalues.png" captions="minicom running the encoder test|The encoder values" size="md" %}{% endif %}

**A number does not change?** That encoder is bad. Check its cable first. If that does not help, replace the motor and encoder. When you are done, flash the everyday firmware again.
