---
title: Flash the SD card
summary: "Copy the MBot Omni image onto a microSD card."
needs: [microSD card, SD card reader, Free space on your laptop for the image]
---

## 1. Download the image

{% if site.data.mbot.images.omni != "" %}<div class="btn-row"><a class="btn btn-maize" href="{{ site.data.mbot.images.omni }}">{% include icon.html name="download" %} Download the MBot Omni image</a></div>

The file ends in `.img.xz`. It is large and can take a while. You do not need to unzip it: Balena Etcher reads it as it is.{% else %}> **Ask course staff for the image.** The MBot Omni image is not on this site yet. Course staff give you the download link. The file name looks like `mbot-omni-server-24.04.3-<date>-Build-<number>.img.xz`.
{: .tip}

You do not need to unzip it: Balena Etcher reads it as it is.{% endif %}

> **Use the Omni image.** The MBot Classic has its own image. The Omni image has the Omni firmware and the Omni robot model.
{: .note}

## 2. Flash it with Balena Etcher

{% include steps/etcher.md %}

**It worked if** Etcher shows "Flash Complete". Leave the card in your laptop for the next step.
