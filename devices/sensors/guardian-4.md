# Guardian 4 sensor

MiniMed Guardian Sensor 4, model MMT-7040.

## Variants

- Guardian 4 sensor for pump use, grey variant with pump-paired transmitter.
- Guardian 4 sensor for standalone use, orange variant with standalone transmitter.
- Grey and orange variants have keyed plastic connectors to prevent mixing.

## Behavior

- 2-hour warm-up.
- No routine fingerstick calibration required.
- Every entered BG reading is used as a calibration check.
- Sensor wear about 7 days, with grace period depending on region.

## Security and keys

- Pump-to-Guardian 4 transmitter link uses SAKE in the 700-series generation.
- Phone-to-Guardian 4 link uses the published Guardian app key database.
- Pump-to-Guardian 4 key database is not publicly known.
- Standalone transmitter is read directly by the Guardian app with SAKE.

## Open-source support

- OpenMinimed/PebbleOS and PythonPumpConnector read pump-paired CGM data over the pump IDD/CGM services.
- Direct standalone transmitter access exists in research tools, but requires the Guardian app key database.

See [Device overview](../../device_overview.md), [Guardian 4 transmitter](../transmitters/guardian-4-transmitter.md), [SAKE key databases](../../protocols/key_databases.md).
