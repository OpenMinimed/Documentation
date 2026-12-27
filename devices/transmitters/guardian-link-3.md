# Guardian Link 3 transmitter

MiniMed Guardian Link 3 transmitter, model MMT-7911.

## Variants

- MMT-7911, also written MMT-7911WW on some labels.
- Pairs with Guardian Sensor 3, MMT-7020 only.
- Not the same as Guardian 2 Link MMT-7775, which works only with Enlite sensors.
- Rechargeable transmitter. Reports recharge battery alerts.
- Used with 600-series and 700-series pumps that support Guardian 3.

## Radio and pairing

- BLE 2.4 GHz link to pump or Guardian Connect app.
- Pump side uses SAKE on 700-series generation; 600-series path uses pump-internal pairing.
- Transmitter stores pairing state. Re-pairing requires removing device on pump.
- Standalone use with Guardian Connect app uses Guardian app key database.

## Data and services

- CGM service and History and Trace service on transmitter.
- Pump or app reads sensor glucose, calibration status, battery and diagnostics.
- HATS on transmitter exposes diagnostic trace pages.

## Open-source support

- CareLink followers read uploaded data.
- No verified direct open driver from OpenMinimed for this transmitter.

See [Device overview](../../device_overview.md), [Guardian 3](../sensors/guardian-3.md), [Guardian Connect](guardian-connect.md).
