<a id="cant-flash"></a>
## I can't flash the control board

You see an error like this when you run `mbot-upload-firmware`:

```text
No accessible RP-series devices in BOOTSEL mode were found.
```
{: .no-copy}

The firmware **did not** flash. Check:

1. **Is the Pico in flashing mode?** Hold RST and BOOTSEL, let go of RST, then BOOTSEL. The buttons are small, so press firmly and in the right order. Do it **before every flash**.
2. **Is the USB cable in?** It must go from the Pico to a Raspberry Pi USB port. The control board must have power too.
3. **Hold BOOTSEL longer.** After you let go of RST, keep holding BOOTSEL for 5 to 10 seconds.
{: .steps}

> **Still failing?** Try another USB cable. If nothing works, the Pico may need to be replaced.
{: .tip}
