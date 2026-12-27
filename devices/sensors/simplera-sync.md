# Simplera Sync

Simplera Sync is the all-in-one disposable CGM sensor for use with MiniMed 780G.

## Variants

- Simplera Sync, model number reported as MMT-5120 in one user guide and MMT-5210 in community notes. Verify exact model.
- All-in-one disposable sensor, no reusable transmitter.

## Pairing and firmware

- Pairing requires a code per sensor. Code is on packaging or shown during pairing.
- Sensor must be paired within about 20 minutes of opening for automatic code check, or code entered manually later.
- Pump firmware update is required on 780G to support Simplera Sync pairing code feature. Community report contradicts earlier Medtronic support statement.
- Community report says switching from Guardian 4 to Simplera Sync requires firmware update.
- 2-hour warm-up.
- Uses BG readings for calibration checks, no routine calibration.

## Protocol

- BLE sensor link to 780G.
- New MiniMed app 1.3.1 also lists Simplera Sync among supported sensor families for MiniMed Flex.
- Not the same pairing workflow as Guardian 4, which pairs transmitter once and then only sensor changes.
- Protocol details not yet publicly documented.

## Open-source support

- CareLink followers read Simplera Sync data after upload.
- No direct open BLE driver yet.

## Open questions

- BLE service and characteristic layout.
- Pairing code derivation and verification.
- Sensor authentication and key storage.
- Difference between standalone and Sync firmware.
- CareLink payload fields for Simplera Sync.

See [Device overview](../../device_overview.md), [Simplera](simplera.md), [780G](../pumps/770g-780g.md), [Simplera app](../apps/simplera-app.md).
