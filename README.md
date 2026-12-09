# Spool Master for Home Assistant

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FIponeRacing%2Fspoolmaster-homeassistant)

Apps for [Spool Master](https://spoolmaster.app), the filament stock and 3D
printer app for iPhone and Android.

## Spool Master companion

Watches the 3D printers on your home network (Klipper, Bambu Lab, Prusa,
OctoPrint, Creality, Elegoo, Anycubic, Flashforge) so the Spool Master app
can send you notifications right away, even when it is closed, and show the
camera and controls when you are away from home. Premium feature of the app.

Nothing to configure in Home Assistant: start the app, then link it from
Spool Master on your phone. See the app's Documentation tab.

## Install

1. Select the button above, or in Home Assistant go to **Settings › Apps ›
   Install app**, open the **⋮** menu, select **Repositories** and add
   `https://github.com/IponeRacing/spoolmaster-homeassistant`.
2. Install **Spool Master companion**, then start it.

Supported: Home Assistant OS and Supervised installations, on aarch64
(Raspberry Pi 4/5, Home Assistant Green and Yellow) and amd64. Home
Assistant Container and Core have no apps: use the Docker image
`ghcr.io/iponeracing/spoolmaster-relay` instead.

## License

The companion is free to use, privately or professionally. It is not open
source: modifying, sharing or reselling it is not allowed. See the license
inside the image (`/usr/local/share/spoolmaster-relay/LICENSE`).
