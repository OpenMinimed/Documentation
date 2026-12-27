# Guardian 3 sensor

MiniMed Guardian Sensor 3, model MMT-7020.

## Variants

- Guardian Sensor 3, model MMT-7020. Regional packaging codes include MMT-7020A and MMT-7020LA. No hardware difference documented.
- 7-day wear, requires calibrations.
- Compatible with two transmitter families:
  - Guardian Link 3, MMT-7911, for pump use. Guardian Link 3 works only with Guardian Sensor 3.
  - Guardian Connect transmitter for standalone use with Guardian Connect app. Guardian Connect product codes 7821-Lxx only work with Guardian Sensor 3.
- Used with 640G, 670G, 770G and 780G region variants depending on transmitter and pump firmware. Medtronic's 640G chart lists Guardian Sensor 3 with Guardian Link 3; 670G lists Guardian Link 3; 770G/780G list Bluetooth Guardian Link 3.
- Guardian 2 Link MMT-7775 is not compatible with Guardian Sensor 3. It is Enlite only.

## Pairing and security

- Pump-paired use goes through Guardian Link 3 transmitter.
- Guardian Connect standalone use goes through Guardian Connect app.
- SAKE layer is used on 700-series pump links and on standalone Guardian Connect app links.
- Guardian 3 and Guardian 4 use different key databases for phone and pump links.

## Behavior

- Calibrations required, typically every 12 hours after initial calibrations.
- Sensor warm-up and calibration prompts shown on pump or app.
- Guardian 3 support varies by pump. 780G region variants may only support Guardian 4.

## Open-source support

- xDrip+ reads Guardian app notifications or CareLink follower data, no direct open BLE driver from OpenMinimed yet.
- CareLink followers read uploaded data.

## Key databases

Phone-to-Guardian key database details are in [SAKE key databases](../../protocols/key_databases.md). Pump-to-CGM key database is not published.

See [Device overview](../../device_overview.md), [Guardian Link 3](../transmitters/guardian-link-3.md), [Guardian 4](guardian-4.md).
