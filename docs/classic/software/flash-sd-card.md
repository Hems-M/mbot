---
title: Flash the SD card
summary: "Copy the MBot Classic headless image onto a microSD card."
needs: [microSD card, SD card reader, Free space on your laptop for the image]
redirect_from:
  - /docs/setup/01-install-os/
---

## 1. Download the image

<div class="btn-row"><a class="btn btn-maize" href="{{ site.data.mbot.images.classic_headless }}">{% include icon.html name="download" %} Download the MBot Classic image</a></div>

The link opens a Dropbox folder. Download the image file in it. It is large and can take a while. You do not need to unzip it: Balena Etcher reads it as it is.

## 2. Flash it with Balena Etcher

{% include steps/etcher.md %}

**It worked if** Etcher shows "Flash Complete". Leave the card in your laptop for the next step.
