# Guardian Connect

Standalone Medtronic CGM system using Guardian Sensor 3 and the Guardian Connect transmitter with the Guardian Connect app.

## Variants

- Guardian Connect transmitter, model MMT-7821. Product codes include MMT-7820LME and 7821-Lxx. Front marking `GC`.
- Pairs with Guardian Sensor 3 (MMT-7020) only.
- Standalone system. Not a pump-paired transmitter. The 670G user guide states that the Guardian Connect transmitter MMT-7821 does not communicate with the 670G pump.
- Guardian Connect 3 transmitter product code MMT-7820LME was discontinued in some regions from September 2024.

## Radio and security

- BLE 4.0 (Bluetooth Smart) at 2.4 GHz to the Guardian Connect app.
- SAKE encryption on the transmitter-to-phone link.
- Uses the Guardian app key database family. Guardian Sensor 3 and Guardian 4 links use different key databases; the published Guardian 4 to phone database is in [SAKE key databases](../../protocols/key_databases.md).

## Data upload

- Guardian Connect app uploads to CareLink.
- CareLink exposes follower endpoints for Guardian Connect data.

## Open-source support

- CareLink followers read Guardian Connect data through CareLink.
- xDrip+ can read Guardian app notifications.

## Sources

- [Medtronic CGM compatibility chart](https://www.medtronic-diabetes.com.au/cgm-compatibility)
- [Guardian Connect system user guide](https://www.medtronicdiabetes.com/sites/default/files/library/download-library/user-guides/GuardianT%20Connect%20CGM%20System%20User%20Guide.PDF)
- [670G system user guide](https://www.accessdata.fda.gov/cdrh_docs/pdf16/P160017c.pdf)

See [Device overview](../../device_overview.md), [Guardian Connect app](../apps/guardian-connect-app.md), [Guardian 3](../sensors/guardian-3.md).
