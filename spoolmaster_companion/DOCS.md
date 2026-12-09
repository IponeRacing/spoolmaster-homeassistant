# Spool Master companion

The companion watches the 3D printers on your home network and lets the
Spool Master app (Premium) send you notifications right away, even when the
app is closed, and show the printer, its camera and its controls when you are
away from home.

## Setup

1. Install this app, then select **Start**. There is nothing to configure
   here. Turning on **Watchdog** is a good idea: Home Assistant then restarts
   the companion if it stops answering.
2. Within 30 minutes, on your phone, connected to the same network as Home
   Assistant, open Spool Master: **Workshop › ⋮ › Connections › The
   companion › Install in 3 steps**, then **It's running, find my
   companion**. The companion shows up as "Home Assistant".
3. Pick the printers the companion should watch and select **Link**.

The app shows a 6-digit number before linking. The same number is in the
**Log** tab of this app ("Empreinte du compagnon"): if both match, your phone
is talking to your companion.

More than 30 minutes after the start, linking is refused for safety:
select **Restart** on this page, then try again from the app.

The printer addresses, serial numbers, access codes and API keys go straight
from your phone to the companion over your home network, encrypted. They are
never sent to the Spool Master server. The companion keeps them in its own
storage, included in your Home Assistant backups.

## Network

The companion uses the network of the Home Assistant machine:

- TCP port 8756, on your home network only: the app finds the companion and
  sends it the printer settings through this port.
- UDP port 8555: remote camera. Away from home on mobile data, video goes
  directly from the companion to your phone through this port. The
  companion opens it on your router by itself when the router allows it
  (UPnP, PCP or NAT-PMP). Otherwise the app tells you which port to forward.

Never expose port 8756 to the internet (port forwarding, reverse proxy,
tunnel).

## Updates

Update this app when Home Assistant offers it. The link with your account
and the printer settings are kept.

## Removing it

First, in the app: **Workshop › ⋮ › Connections › The companion › Remove
access**. Then uninstall this app. Uninstalling deletes the companion's
storage: to use it again, install it and link it again from the app.
