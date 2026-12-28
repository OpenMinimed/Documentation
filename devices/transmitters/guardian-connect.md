# Guardian Connect

Standalone Medtronic CGM system using Guardian Sensor 3 and the Guardian Connect transmitter with the Guardian Connect app.

## Variants

- Guardian Connect transmitter, model MMT-7821 and MMT-7821L. Product codes include MMT-7820LME and 7821-Lxx. Front marking `GC`.
- Sensor compatibility depends on product code. Guardian Connect kits are listed with Enlite (MMT-7008) and with Guardian Sensor 3 (MMT-7020). The Medtronic compatibility chart says `7821-Lxx` codes (including the letter L) work only with Guardian Sensor 3.
- Standalone system. Not a pump-paired transmitter. The 670G user guide states that the Guardian Connect transmitter MMT-7821 does not communicate with the 670G pump.
- Guardian Connect 3 transmitter product code MMT-7820LME was discontinued in some regions from September 2024.

## Radio and security

- BLE 4.0 (Bluetooth Smart) at 2.4 GHz to the Guardian Connect app.
- Official Guardian Connect app versions 3.2.0 to 3.5.0 (EU) and 4.1.0 to 4.3.0 (US) use private service `b0202e40-008b-11e3-a5f3-0002a5d5c51b` and its 12 vendor characteristics. They do not reference CGMS `0x181F` or SAKE service `0xFE82`.
- Session security uses AES-128-CTR, HMAC-SHA256 and CRC-16/CCITT-FALSE, with a fixed 16-byte `MASTER_KEY` in app constants and a random per-install `AppKey`. This link does not use the SAKE key databases.
- The third-party [MMT7821-Client](../apps/mmt7821-client.md) app implements the same private GATT service and crypto flow. OpenMinimed has not verified it on hardware.

## Data upload

- Guardian Connect app uploads to CareLink.
- CareLink exposes follower endpoints for Guardian Connect data.

## Open-source support

- [MMT7821-Client](../apps/mmt7821-client.md) is a third-party GPL-3.0 Android client for direct BLE access to the MMT-7821. It lists Enlite and Guardian Sensor 3 support.
- CareLink followers read Guardian Connect data through CareLink.
- xDrip+ can read Guardian app notifications.

## Sources

- [Medtronic CGM compatibility chart](https://www.medtronic-diabetes.com.au/cgm-compatibility)
- [Medtronic product compatibility chart](https://hcp.medtronic-diabetes.com.au/sites/default/files/compatibility_chart_780g.pdf)
- [Guardian Connect system user guide](https://www.medtronicdiabetes.com/sites/default/files/library/download-library/user-guides/GuardianT%20Connect%20CGM%20System%20User%20Guide.PDF)
- [Guardian Connect user guide with Enlite and Guardian Sensor 3 variants](https://resources.cloud.medtronic-diabetes.com/sites/prd/files/documents/2022-03/guardian-connect-aplicatie-32-lot-1.pdf)
- [670G system user guide](https://www.accessdata.fda.gov/cdrh_docs/pdf16/P160017c.pdf)
- [MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client)
- [APK inventory](../apps/apk_inventory.md)

See [Device overview](../../device_overview.md), [Guardian Connect app](../apps/guardian-connect-app.md), [MMT7821-Client](../apps/mmt7821-client.md), [Guardian 3](../sensors/guardian-3.md).
