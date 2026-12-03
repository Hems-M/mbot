---
title: Flash the SD card
summary: "Copy the MBot Omni image onto a microSD card."
needs: [microSD card, SD card reader, Free space on your laptop for the image]
---

## 1. Download the image

<div class="btn-row"><a class="btn btn-maize" href="{{ site.data.mbot.images.full_omni }}">{% include icon.html name="download" %} Download the MBot Omni image</a></div>

The file ends in `.img.gz`. You do not need to unzip it. It has everything for the Omni: the MBot code, the web app and mapping.

## 2. Flash it with Balena Etcher

{% include steps/etcher.md %}

**It worked if** Etcher shows "Flash Complete". Leave the card in your laptop for the next step.
