# Changelog

## 1.6.3

- Built from `ghcr.io/iponeracing/spoolmaster-relay:1.6.3`.
- Elegoo Centauri Carbon 2: reconnects cleanly when the printer still
  holds the previous registration ("already registered").
- Klipper and Centauri Carbon 2: actual print speed in mm/s.
- QIDI Box (Qidi Q2, Plus4, Max4): slots, material, colour, loaded slot.

## 1.6.2

- Built from `ghcr.io/iponeracing/spoolmaster-relay:1.6.2`.
- Bambu Lab (developer mode): load and unload an AMS slot, move the axes.

## 1.6.1

- Built from `ghcr.io/iponeracing/spoolmaster-relay:1.6.1`.
- Anycubic (stock firmware): empty filament slots shown as empty, nozzle
  target kept while preheating.
- Elegoo Centauri Carbon: files on the USB drive found and started.
- OctoPrint: flow from 50 to 150 %.
- Slot setup and file thumbnails offered remotely only when the printer
  supports them.

## 1.6.0

- First version for Home Assistant, built from the companion image
  `ghcr.io/iponeracing/spoolmaster-relay:1.6.0`.
- Relays the remote orders of the Spool Master app 2.1.0: firmware
  restart, speed profiles, named fans, filtration, flow, calibrations
  (only after the "bed is clear" confirmation on the phone), file
  deletion, start with slot mapping and options, filament load and unload,
  slot setup from the stock.
- Remote reading of the printer history, print queue, power devices,
  object exclusion, Spoolman and file thumbnails.
