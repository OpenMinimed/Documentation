# Contour Next Link 2.4

Roche Contour Next Link 2.4 blood glucose meter and USB radio bridge.

## Role

- Acts as blood glucose meter and RF bridge to Medtronic 600-series pumps.
- Plugs into USB on a PC or single-board computer.
- Used by CareLink Uploader and by third-party 600-series readers.
- 670G has no cloud connection in this path. The PC or gateway uploads data.

## Protocol

- USB HID interface carries pump and meter communication.
- `pazaan/decoding-contour-next-link` documents packet structure and history decoding.
- Tidepool uploader has Medtronic 600-series packet structure notes.
- `ondrej1024/ddguard` reads 640G/670G through this meter on a Raspberry Pi or similar.
- `pazaan/600SeriesAndroidUploader` archived 2022.

## Open issues

- USB-only bridge, no direct BLE pump link.
- Legacy tooling in Python 2 era, needs maintenance.
- 600-series packet details and firmware update path not fully documented.

See [Device overview](../../device_overview.md), [600-series pumps](../pumps/530g-630g-640g-670g.md), [CareLink Uploader](../apps/carelink-uploader.md).
