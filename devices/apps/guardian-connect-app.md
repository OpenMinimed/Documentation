# Guardian Connect app

Older Medtronic app for the standalone Guardian Connect CGM system.

## Role

- Pairs with Guardian Connect transmitter (MMT-7821) and Guardian Sensor 3. Earlier Guardian Connect kits used Enlite.
- Displays sensor glucose, trend and alerts.
- Uploads to CareLink.

## Status

- Superseded by later Guardian app generation and shared Medtronic app plans.
- CareLink still exposes Guardian Connect family endpoints.
- xDrip+ and CareLink followers can read uploaded data.

## Security and protocol

- BLE link to transmitter.
- Official app versions 3.2.0 to 3.5.0 (EU) and 4.1.0 to 4.3.0 (US) use the private service `b0202e40-008b-11e3-a5f3-0002a5d5c51b` and its 12 vendor characteristics. They do not reference CGMS `0x181F`, `0x2AA7`, `0x2AAC` or SAKE service `0xFE82`.
- The APKs ship only `libsqlcipher.so` as native library and contain no `libandroid-sake-lib.so`, `SakeJNI` or `SakeClient` code.
- Session security uses AES-128-CTR, HMAC-SHA256 and CRC-16/CCITT-FALSE, with a fixed 16-byte `MASTER_KEY` in app constants and a random per-install `AppKey`.
- This link does not use the SAKE key databases. Protocol details are on the [MMT7821-Client](mmt7821-client.md) page.

## Third-party client

- [MMT7821-Client](mmt7821-client.md) is an independent GPL-3.0 Android client for direct BLE access to the MMT-7821.
- Its code implements the same private GATT service and crypto flow as the official app. OpenMinimed has not verified it on hardware.

## Sources

- [MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client)
- [APK inventory](apk_inventory.md)

See [Device overview](../../device_overview.md), [Guardian app](guardian-app.md), [Guardian Connect](../transmitters/guardian-connect.md), [MMT7821-Client](mmt7821-client.md).
