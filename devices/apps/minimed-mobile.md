# MiniMed Mobile

Medtronic companion app for 700-series pumps. Android and iOS versions.

## Role

- Pairs with 700-series pump over BLE SAKE.
- Reads pump status, CGM, IDD history, annunciations and settings.
- Uploads periodic data and HATS snapshots to CareLink.
- Relays pump-to-Teneo secure session for firmware updates.
- Shows pump data and sends some housekeeping writes such as Reset Status and Connection Parameters terminate.
- Does not dose insulin or change therapy settings from the app for these pump generations.

## Platform and security

- Android package `com.medtronic.diabetes.minimedmobile.eu`.
- Older Android builds are readable; newer builds are protected by app shielding.
- iOS builds have readable class names and FotaKit; the main binary is obfuscated.
- Pairing requires internet and device integrity checks because the app fetches the SAKE key database from Teneo.

## Pairing

- App advertises as peripheral `Mobile <digits>` (six digits in MiniMed Mobile; up to seven ASCII characters after `Mobile ` in general).
- Pump scans and connects. Legacy BLE pairing, then SAKE handshake.
- App uses advertising service `0xFE82` for pairing and `0xFE81` for reconnect.
- Pump pairs with one mobile app at a time.
- Key database for MiniMed Mobile to pump is published in [SAKE key databases](../../protocols/key_databases.md).

## CareLink upload

- Uploads periodic pump data to CareLink, skipped when unchanged.
- Uploads a HATS snapshot about once per 24 hours, or on manual upload.
- Snapshot uses HATS and the pump-to-cloud secure session.
- Private upload flow and endpoint notes: [CareLink overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink/overview.md) and [HATS and CareLink upload](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink/hats-upload.md).

## Firmware update

- Uses the Teneo FOTA flow through the pump Firmware Update, Secure Session and Certificate Management services.
- Private flow details: [FOTA overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/fota/fota-overview.md).

See [Device overview](../../device_overview.md), [SAKE](../../protocols/sake.md), [GATT Streaming](../../protocols/gatt-streaming.md).
