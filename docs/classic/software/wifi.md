---
title: Join Wi-Fi
summary: "Connect the robot to MWireless with one command. You only do this once."
needs: [Your uniqname and UM password, SSH terminal on the robot (step 3)]
---

## Which Wi-Fi?

| Where you are | What to do |
|---|---|
| **UM campus (MWireless)** | Follow the steps on this page. |
| **Home, or a phone hotspot** | Put the Wi-Fi name and password in `mbot_config.txt` ([step 2]({{ site.baseurl }}/docs/classic/software/configure/)) and restart the robot. Skip this page. |
| **No Wi-Fi at all** | Stay on the robot's hotspot. Use `{{ site.data.mbot.hotspot_ip }}` as the robot's address. You will not have internet on the robot. |

## Join MWireless

1. In the SSH terminal on the robot (from step 3), run:
   ```bash
   sudo mwireless-setup
   ```
   If it asks `[sudo] password for mbot:`, that is the robot password: `{{ site.data.mbot.password }}`
2. The tool shows four steps. **Step 1** (system check) and **Step 2** (clock and certificates) run by themselves. Each shows a ✓ when it passes.
3. **Step 3, course account.** At `U-M uniqname`, type the uniqname your course tells you to use (the example in the prompt is a course account such as `rob550xx`). Ask course staff if you are not sure which one.
4. At **PASSWORD**, type the UM password for that uniqname. At **AGAIN**, type it once more. Nothing shows while you type.
5. Check the **Identity** line shows the right `uniqname@umich.edu`. Read the **HEADS-UP** box, then type `Y` and press Enter at `Continue? [Y/n]`.
6. **Step 4, connect.** The robot turns off its hotspot and joins MWireless. **Your SSH window freezes or closes after about 5 seconds.** This is expected: the hotspot you were on is gone. Close the window.
7. Join your laptop back to **MWireless**.
8. Look at the robot's screen. After a short wait it shows the robot's **new campus IP address**. Write it down.
{: .steps}

{% include clip.html file="mwireless-setup.mp4" poster="mwireless-setup.jpg" caption="sudo mwireless-setup from the robot's hotspot. The uniqname and identity are blurred. The video ends when the SSH session drops, which is expected." %}

**It worked if** the screen shows an IP address and you can connect with it:

```bash
ssh {{ site.data.mbot.user }}@<new-robot-ip>
```

The robot saves your login, so it joins MWireless by itself every time it starts. Run `sudo mwireless-setup` again only if you change your UM password.

## Check the connection

| Command | What it tells you |
|---|---|
| `sudo mwireless-setup --status` | Whether the robot is set up for MWireless and connected. |
| `sudo mwireless-setup --diagnose` | Details on what went wrong. Send this output to course staff if you need help. |

## If it did not work

> **Wrong password?** The tool tries **only once**, so a typo does not lock your UM account. Then it turns the hotspot back on within 1 to 2 minutes. Join `<robot-name>-AP` again, connect with `ssh {{ site.data.mbot.user }}@{{ site.data.mbot.hotspot_ip }}`, run `sudo mwireless-setup --status` to see what happened, then run `sudo mwireless-setup` again.
{: .warn}

- **No IP on the screen after a few minutes:** restart the robot. If the hotspot comes back, connect to it and run `sudo mwireless-setup --diagnose`.
- **The robot is on MWireless but SSH does not connect:** check your laptop is on **MWireless** too (not MGuest, not the hotspot).
- More fixes: [Classic network problems]({{ site.baseurl }}/docs/help/classic/#network).
