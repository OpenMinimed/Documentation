# Guardian Connect

Standalone Medtronic CGM system using Guardian Sensor 3 and Guardian Connect transmitter with the Guardian Connect app.

## Variants

- Guardian Connect transmitter with Guardian Sensor 3.
- Not a pump-paired system. Used with Guardian Connect app.
- CareLink `monitor/data` device family `GUARDIAN` maps to Guardian Connect endpoints.

## Radio and security

- BLE link to phone app.
- SAKE encryption on transmitter link.
- Uses Guardian app key database family.

## Data upload

- Guardian Connect app uploads to CareLink.
- CareLink exposes follower endpoints for Guardian Connect data.

## Open-source support

- CareLink followers read Guardian Connect data through CareLink.
- xDrip+ can read Guardian app notifications.

See [Device overview](../../device_overview.md), [Guardian Connect app](../apps/guardian-connect-app.md), [Guardian 3](../sensors/guardian-3.md).
