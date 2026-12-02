---
title: Help
summary: "The MBot Classic and the MBot Omni run different software, so their fixes are different. Pick your robot."
toc: false
redirect_from:
  - /docs/troubleshooting/
  - /docs/troubleshooting/hardware/
  - /docs/troubleshooting/software/
  - /docs/troubleshooting/networking/
  - /docs/help/hardware/
  - /docs/help/software/
  - /docs/help/network/
---

<div class="cards cards-2">
  <a class="card" href="{{ '/docs/help/classic/' | relative_url }}">
    <div class="card-img"><img src="{{ '/assets/images/mbot-no-bkg.png' | relative_url }}" alt="MBot Classic"></div>
    <span class="card-title">MBot Classic help</span>
    <p class="card-text">Headless setup with ROS 2: driving, flashing, Wi-Fi, services and hardware.</p>
    <span class="card-go">Open Classic help {% include icon.html name="arrow-right" %}</span>
  </a>
  <a class="card" href="{{ '/docs/help/omni/' | relative_url }}">
    <div class="card-img"><img src="{{ '/assets/images/mbot-omni-no-bkg.png' | relative_url }}" alt="MBot Omni"></div>
    <span class="card-title">MBot Omni help</span>
    <p class="card-text">Desktop setup with the LCM software: driving, flashing, Wi-Fi, mapping and hardware.</p>
    <span class="card-go">Open Omni help {% include icon.html name="arrow-right" %}</span>
  </a>
</div>

Not sure which robot you have? The Classic has **two** wheels and a Raspberry Pi 5. The Omni has **three** omni wheels and a Raspberry Pi 4.

Still stuck? Email [{{ site.help_email }}](mailto:{{ site.help_email }}) with your robot name and what you tried, or [report a problem on GitHub]({{ site.issues_url }}).
