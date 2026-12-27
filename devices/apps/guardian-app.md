# Guardian app

Medtronic Guardian app for standalone Guardian CGM transmitters.

## Role

- Pairs with Guardian 4 standalone transmitter and older Guardian Connect transmitters over BLE.
- Uses SAKE to talk to transmitter.
- Reads CGM values, calibration state, battery and traces.
- Uploads periodic CGM data and periodic snapshots to CareLink.
- Can start sensor sessions and calibrations for standalone transmitter.

## Platform

- Android package `com.medtronic.diabetes.guardian`.
- Android 1.3.4/1.6.0 analyzed.
- Flutter UI with native security and crypto libraries.
- Guardian Connect app is older separate app.

## Pairing and security

- BLE peripheral transmitter, phone central.
- SAKE handshake using Guardian app key database.
- Published key database covers Guardian 4 to phone.
- App has app shielding and certificate pinning.

## Data

- CGM service, battery, battery level, calibration status, sensor session times and trend.
- HATS on transmitter for diagnostic trace.
- Periodic upload cadence and upload field layout are in the private [CareLink upload flows](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink/upload-flows.md).

## Open-source support

- xDrip+ reads Guardian app notifications.
- CareLink followers read uploaded data.
- Direct standalone CGM reading is possible with key database and reverse-engineered GATT services.

## Related private documentation

Transmitter HATS layout and CareLink upload flow are in the private [HATS and CareLink upload](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink/hats-upload.md) notes. No dedicated Guardian app protocol page exists yet.

See [Device overview](../../device_overview.md), [Guardian 4 transmitter](../transmitters/guardian-4-transmitter.md), [Guardian Connect](guardian-connect-app.md).
