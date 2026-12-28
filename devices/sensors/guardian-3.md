# Guardian 3 sensor

MiniMed Guardian Sensor 3, model MMT-7020.

## Variants

- Guardian Sensor 3, model MMT-7020. Regional packaging codes include MMT-7020C5, MMT-7020C, MMT-7020D, MMT-7020A and MMT-7020LA. No hardware difference documented.
- 7-day wear, requires calibrations.
- The same sensor works with three transmitter families:
  - **Guardian Link 3 RF transmitter** (MMT-7811; kit MMT-7810 / MMT-7810W1; front marking `G`): for MiniMed 630G, 640G and 670G pumps. Uses 2.4 GHz IEEE 802.15.4 proprietary Medtronic RF (Tel-D in the FDA 770G SSED), not Bluetooth/BLE. Not compatible with 700-series pumps or phone apps.
  - **Bluetooth Guardian Link 3 transmitter** (MMT-7911 / MMT-7911W1; kit MMT-7910; front marking `GL3`; product code MMT-7911W5): for MiniMed 770G and 780G pumps only. Uses BLE 2.4 GHz. Not compatible with 640G or 670G.
  - **Guardian Connect transmitter** (MMT-7821; product code MMT-7820LME / 7821-Lxx; front marking `GC`): standalone BLE 4.0 transmitter for the Guardian Connect app. Not a pump transmitter and not compatible with 640G/670G pumps.
- Guardian 2 Link MMT-7775 is not compatible with Guardian Sensor 3. It is Enlite only.

## Pairing and security

- 600-series pump use goes through the Guardian Link 3 RF transmitter. It uses proprietary IEEE 802.15.4 RF pairing, not BLE SAKE.
- 700-series pump use goes through the Bluetooth Guardian Link 3 transmitter and uses BLE with SAKE.
- Standalone use goes through the Guardian Connect transmitter (MMT-7821) and Guardian Connect app. Official app versions 3.2.0 to 3.5.0 (EU) and 4.1.0 to 4.3.0 (US) use private service `b0202e40-...` with AES-128-CTR and HMAC-SHA256, not CGMS `0x181F` or SAKE.
- The third-party [MMT7821-Client](../apps/mmt7821-client.md) app implements the same private GATT service and crypto flow for direct MMT-7821 access. OpenMinimed has not verified it on hardware.
- Guardian 3 and Guardian 4 use different key databases for phone and pump links. The Guardian Connect MMT-7821 link does not use SAKE key databases.

## Behavior

- Calibrations required, typically every 12 hours after initial calibrations.
- Sensor warm-up and calibration prompts shown on pump or app.
- Guardian 3 support varies by pump. 780G region variants may support Guardian 4 instead of Guardian 3.

## Open-source support

- [MMT7821-Client](../apps/mmt7821-client.md) is a third-party GPL-3.0 Android client that claims direct BLE support for MMT-7821 with Enlite and Guardian Sensor 3.
- xDrip+ reads Guardian app notifications or CareLink follower data. No direct open BLE driver from OpenMinimed yet.
- CareLink followers read uploaded data.

## Key databases

SAKE phone-to-Guardian key database details are in [SAKE key databases](../../protocols/key_databases.md). The Guardian Connect MMT-7821 phone link does not use SAKE; it uses a fixed 16-byte key in the app and a random per-install key. Pump-to-CGM key database is not published.

## Sources

- [Medtronic CGM compatibility chart](https://www.medtronic-diabetes.com.au/cgm-compatibility)
- [Medtronic sensor communication page](https://www.minimed.com/en-us/support/product-support/sensors/sensor-communication)
- [Guardian Link 3 RF transmitter user guide](https://www.minimed.com/content/dam/documents/en-us/Guardian-Link-3-Transmitter-User-Guide.pdf.coredownload.inline.pdf)
- [Guardian Link 3 Bluetooth transmitter user guide](https://www.minimed.com/content/dam/documents/en-us/Guardian-Link-3-Transmitter-with-MiniMed-770G-User-Guide.pdf.coredownload.inline.pdf)
- [Guardian Connect transmitter user guide](https://www.medtronicdiabetes.com/sites/default/files/library/download-library/user-guides/GuardianT%20Connect%20CGM%20System%20User%20Guide.PDF)
- [FDA 770G SSED P160017S076](https://www.accessdata.fda.gov/cdrh_docs/pdf16/P160017S076B.pdf)
- [MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client)
- [APK inventory](../apps/apk_inventory.md)

See [Device overview](../../device_overview.md), [Guardian Link 3](../transmitters/guardian-link-3.md), [Guardian Connect](../transmitters/guardian-connect.md), [MMT7821-Client](../apps/mmt7821-client.md), [Guardian 4](guardian-4.md).
