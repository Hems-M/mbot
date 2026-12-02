1. **Put the SD card in your laptop** (if you took it out after flashing).

   > If a message says the drive has a problem or asks to "fix" or "scan" it, **ignore it**. Close the message.
   {: .warn}

{% if include.robot == "classic" %}2. **Open the drive called `system-boot`** in File Explorer (Windows) or Finder (Mac). The name can be a little different on some laptops; it is the small drive that holds `mbot_config.txt`.

   {% include gallery.html dir="/assets/images/setup/" files="sd_device.png" captions="Example from the Omni card, where the drive is called bootfs. On the Classic it is called system-boot." size="md" %}{% else %}2. **Open the drive called `bootfs`** in File Explorer (Windows) or Finder (Mac).

   {% include gallery.html dir="/assets/images/setup/" files="sd_device.png" captions="The SD card shows up as bootfs" size="md" %}{% endif %}

3. **Open `mbot_config.txt`** with any text editor (Notepad, TextEdit, VS Code).

   {% include gallery.html dir="/assets/images/setup/" files="mbot_config.png,mbot_config_contents.png" captions="mbot_config.txt on the card|What the file looks like" size="md" %}

4. **Change the settings** in the table below, then **save** the file.
5. **Eject the SD card** before you pull it out. Pulling it out without ejecting can break the card.
6. **Put the SD card in the Raspberry Pi.** The slot is on the bottom, on the side opposite the USB ports.
{: .steps}

## The settings

The file has one setting per line, written as `name=value`, for example:

```ini
mbot_hostname=mbot-0000
mbot_ap_password={{ site.data.mbot.hotspot_password }}
new_wifi_ssid=HomeWifiSSID
new_wifi_password=HomeWifiPassword
```

| Setting | What to put | Needed? |
|---|---|---|
| `mbot_hostname` | Your robot's name. Course staff give you this. Make it match the label on your robot. Use letters, numbers and dashes. | **Yes** |
| `mbot_ap_password` | Password for the robot's hotspot. Default: `{{ site.data.mbot.hotspot_password }}` | Leave as is unless told to change it |
| `new_wifi_ssid` | Name of a normal Wi-Fi network, for example your home Wi-Fi | Only for home or phone hotspot Wi-Fi |
| `new_wifi_password` | Password for that Wi-Fi network | Only with `new_wifi_ssid` |

> **MWireless is not set here.** University Wi-Fi needs your own login, so you set it up in the "Join Wi-Fi" step. If you are on campus, leave the Wi-Fi lines as they are.
{: .tip}

> **Students:** course staff may give you the values for your class. Use theirs.
{: .tip}
