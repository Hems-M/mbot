---
title: MBot Classic hardware problems
eyebrow: Help · MBot Classic
summary: "Fixes for wheels, motors, encoders, the control board and the Raspberry Pi 5 on the MBot Classic."
---

{% include help/wheels.md robot="classic" %}

<a id="pi-will-not-start"></a>
## The Pi will not start (red light flashing)

The **STAT** light next to the SD slot flashes **4 long, then 5 short**. This means a firmware error. It can happen when the SD card had another system on it before. ([All light codes](https://www.raspberrypi.com/documentation/computers/configuration.html#led-warning-flash-codes))

You need a laptop and an SD card reader.

1. Install **Raspberry Pi Imager** from [raspberrypi.com/software](https://www.raspberrypi.com/software/).
2. In Imager choose:
   - Device: **Raspberry Pi 5**
   - Operating system: **Misc utility images > Bootloader (Pi 5 family) > SD Card Boot**
   - Storage: **your SD card**
3. Write it, put the card in the Pi, and turn it on.
4. **It worked if** the green light keeps blinking (or a connected monitor turns fully green).
5. Turn the robot off and [flash the MBot image]({{ site.baseurl }}/docs/classic/software/flash-sd-card/) onto the card again.
{: .steps}

> **Do not unplug or swap the camera while the robot is on.** It can leave the camera stuck until the next restart. Turn off, wait 30 seconds, swap, turn on.
{: .warn}
