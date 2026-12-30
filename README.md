![Wattful. See where every watt goes](pictures/social.png)

# Wattful

A battery monitor for the Mac that draws the battery as what it is: a vessel that fills and drains. Watts from the adapter pour in at the top, watts used by your Mac flow out at the bottom, and the level is your charge.

**[Download Wattful 1.0](https://github.com/C0MPL3XDEV/wattful/releases/latest/download/Wattful.dmg)** (3.0 MB, free). It needs macOS 26 or later and a Mac with Apple silicon.

![The overview: 65 watts in, 10 watts out, battery at 68%](pictures/overview.png)

## What it shows

- **Watts in and out**, measured every second while you look: adapter, Mac and battery
- **Current, voltage and temperature** of the battery, time to full and time left
- **History** of charge, power use and temperature for up to 90 days, with export to CSV
- **Health**: maximum capacity, cycles and the voltage of each cell
- **Adapter**: rated power, power actually drawn and every voltage it offers over USB-C
- **Menu bar**: charge and watts always in view, everything else one click away
- **Alerts**, if you want them: low battery, a charge level you choose, fully charged, too hot, adapter too weak

![History: charge and power use over the last 24 hours](pictures/history.png)

## Opening it the first time

Apple hasn't notarized Wattful yet, so macOS stops it once and asks you to confirm. After that it opens like any other app.

1. Drag Wattful to Applications and double-click it. macOS says it can't check the app: click **Done**.
2. Open **System Settings**, choose **Privacy & Security** and scroll down to **Security**.
3. Click **Open Anyway** and confirm with your password. The button stays there for about an hour after you try.

## Privacy

No account, no tracking. Your history stays on your Mac. Once a day Wattful asks this repository for the number of the latest version, and you can turn that off in Settings. The details are in the [privacy policy](https://wattful.carminedev.it/privacy.html).

## Something wrong, or missing?

[Open an issue](https://github.com/C0MPL3XDEV/wattful/issues/new/choose). Common questions are answered on the [support page](https://wattful.carminedev.it/support.html).

This repository holds the releases and the issues, not the source code.

© 2026 [Carmine Chessa](https://carminedev.it)
