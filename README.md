# Raspberry Pi Magic Mirror

I built a portrait-mode MagicMirror kiosk on a Raspberry Pi 4. This is a build log, not a system backup.

## MagicMirror

The kiosk runs on 64-bit Raspberry Pi OS. Chromium displays the mirror, PM2 manages the application, and systemd runs supporting services. The build included calendar and weather widgets, a photo slideshow, and an event-triggered camera preview. For the preview, I switched between camera sources instead of displaying multiple video streams at once.

One reliability lesson: a Wi-Fi connection can look healthy while packets no longer reach the gateway. I disabled Wi-Fi power saving and added a systemd timer to monitor connectivity and attempt recovery.

## December 5, 2026: tracking down a full disk

The Pi was reachable over SSH, but MagicMirror wasn't responding on its usual local port. The 32 GB microSD card had no space available on its root filesystem, and a single PM2 application log occupied about 19 GiB. I haven't confirmed why the log grew or whether reclaiming space alone will restore the mirror.

Next: make a current private backup, identify the noisy log source, set up bounded log rotation, and verify that the mirror starts.

## What's intentionally private

Real device inventories, addresses, credentials, calendar URLs, household media, raw logs, and backups aren't part of this project. Examples and demos will use dummy values.
