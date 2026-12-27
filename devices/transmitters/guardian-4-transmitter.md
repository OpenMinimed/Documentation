# Guardian 4 transmitter

MiniMed Guardian 4 transmitter, model MMT-7841x.

## Variants

- MMT-7841x. Suffix indicates variant or revision.
- Grey variant for pump use, compatible with pump-paired Guardian 4 sensor.
- Orange or Q variant for standalone use with Guardian app.
- Revision codes reported: G003 for pump-paired, G201 for standalone. Verify label.
- Model numbers in public captures: MMT-7841ZW and MMT-7841QZW.

## Radio and pairing

- BLE 2.4 GHz.
- Pump-paired grey transmitter pairs to pump and sensor. Sensor connects to transmitter; transmitter sends SG to pump.
- Transmitter pairing is one-time. Sensor changes do not repeat transmitter pairing.
- Standalone orange transmitter pairs directly to Guardian app over BLE with SAKE.
- Published [Guardian app key database](../../protocols/key_databases.md) works for Guardian 4 to phone link.
- Pump to Guardian 4 transmitter key database is not publicly known.
- Plastic keying prevents mixing grey and orange sensors between transmitter variants.

## Behavior

- 2-hour warm-up.
- No routine calibrations.
- Sensor wear about 7 days.
- Service layout and connection parameters are not yet documented publicly.

## Open-source support

- Pump-paired CGM is read through pump IDD/CGM services by OpenMinimed PebbleOS and PythonPumpConnector.
- Standalone direct access possible with Guardian app key database in research tools.
- CareLink followers read uploaded data.

See [Device overview](../../device_overview.md), [Guardian 4](../sensors/guardian-4.md), [SAKE key databases](../../protocols/key_databases.md).
