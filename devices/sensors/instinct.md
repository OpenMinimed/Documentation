# Instinct sensor

Instinct is an Abbott-made disposable sensor integrated into the new-generation MiniMed system. It requires the new MiniMed app and an NFC-capable phone to start.

## Variants

- Instinct sensor, 15-day wear plus grace period.
- SKUs reported: 78893-01, 78953-01, 78955-01.
- Paired with the MiniMed Flex pump through the new MiniMed app (iOS 1.3.1, Android 1.2.1). Earlier 780G MMT-1884/1885/1886 interface 1.3 compatibility reports are unverified.

## Pairing and workflow

- Phone must be paired to the pump and run the new MiniMed app.
- User taps phone to sensor over NFC (ISO 15693). The app reads the sensor BLE address and pairing PIN and hands them to the pump.
- Phone never talks BLE to the sensor. The pump owns the sensor BLE link and relays glucose and alerts to the app.
- Glucose reaches pump and app through the pump link.
- Requires NFC-capable phone. Phone communicates with pump over BLE TLS, not SAKE.

## Sensor behavior

- Factory calibrated. Does not use BG readings to update sensor values. Uses BG checks instead.
- Warm-up about 1 hour.
- Severe low fixed limit moves to 55/64 mg/dL on sensor type change.
- Sensor pairing is per sensor, unlike Guardian 4 transmitter pairing.
- New MiniMed app 1.3.1 also lists Simplera Sync and Guardian 4 among supported sensor families.

## Open-source support

- CareLink followers read uploaded data.
- No direct open BLE or NFC driver for Instinct yet.

## Related private documentation

New app protocol and Flex/Instinct pairing details are in the private [Flex app overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/overview.md), [Flex pairing and handshake](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/pairing-and-handshake.md) and [Flex pump and Instinct notes](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/devices/flex-pump.md).

See [Device overview](../../device_overview.md), [New MiniMed app](../apps/minimed-instinct.md), [Flex and Fit](../pumps/flex-fit.md).
