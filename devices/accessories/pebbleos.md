# PebbleOS direct MiniMed link

OpenMinimed PebbleOS fork with a direct BLE link from a Pebble watch to a MiniMed 780G pump.

Public code and docs: [OpenMinimed/PebbleOS](https://github.com/OpenMinimed/PebbleOS), branch `dev/v4.48.3`.

## What it proves on real hardware

- Watch advertises `0xFE82` for first pairing and `0xFE81` for reconnect as `Mobile PB`.
- Legacy BLE pairing then SAKE handshake.
- Watch acts as GATT client on the same connection.
- Dual mode keeps phone and pump connections at once. The pump link is hidden from the rest of the firmware.
- SAKE AES-128, CMAC and session cipher run on device.
- GATT requests for IOB, therapy state, Reset Status and history work.
- Backfill and late SG sample behavior observed.
- Annunciations and pump alerts received and categorized.
- Sensor debug and warm-up state observed.
- Pairing and forgetting can disagree between watch and pump.
- Stand-By Mode cuts Bluetooth after 30 minutes without motion.

## Practical limits

- 780G with SAKE service only. Other pump models are not supported.
- Pump keeps its own paired-device limit. Watch uses one slot.
- Flash and RAM limits matter. MiniMed SAKE base cost is about 49 KiB flash and 12.9 KiB RAM on Pebble Time 2.
- Console and voice endpoint costs measured for Pebble 2 Duo.
- Read-only for therapy. Never doses, calibrates or changes pump settings. Sends housekeeping writes such as Reset Status.

## Protocol details

- Dual BLE connection with NimBLE.
- SAKE GATT server and handshake driver in `subsys/bluetooth/minimed_sake_service.c`.
- GATT client transport in `subsys/bluetooth/minimed_transport_nimble.c`.
- SAKE crypto in `pebble/services/minimed/core/minimed_sake_*.c`.
- Pump session in `pebble/services/minimed/minimed_session.c`.
- Watchface messages over AppMessage.

## Source documents on branch

- `minimed-docs/pump-link.md`
- `minimed-docs/live-data.md`
- `minimed-docs/history-export.md`
- `minimed-docs/pump-alerts.md`
- `minimed-docs/sensor-debug.md`
- `minimed-docs/README.md`

See [Device overview](../../device_overview.md), [GATT Streaming](../../protocols/gatt-streaming.md), [SAKE](../../protocols/sake.md), [Ecosystem](../../ecosystem/related_projects.md).
