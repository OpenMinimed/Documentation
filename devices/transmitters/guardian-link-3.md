# Guardian Link 3 transmitter

MiniMed Guardian Link 3 transmitter family. Both variants pair only with the Guardian Sensor 3 (MMT-7020).

## Variants

| Variant | Model and product code | Front marking | Compatible pumps | Radio | Protocol |
|---|---|---|---|---|---|
| Guardian Link 3 (non-Bluetooth RF) | Transmitter MMT-7811; kit MMT-7810 / MMT-7810W1 | `G` | MiniMed 630G, 640G and 670G | 2.4 GHz IEEE 802.15.4 proprietary Medtronic RF | Tel-D (FDA 770G SSED) / proprietary RF; not BLE, not SAKE |
| Bluetooth Guardian Link 3 | Transmitter MMT-7911 / MMT-7911W1; kit MMT-7910; product code MMT-7911W5 | `GL3` | MiniMed 770G and 780G only; not compatible with 640G or 670G | BLE 2.4 GHz (Bluetooth 4.0 / 4.2 LE) | BLE with SAKE on 700-series pump links |

- Also written MMT-7911WW on some labels.
- Not the same as Guardian 2 Link MMT-7775, which works only with Enlite sensors.
- Not the same as the Guardian Connect transmitter MMT-7821, which is a standalone BLE transmitter for the Guardian Connect app.
- Rechargeable transmitter. Reports recharge battery alerts.

## Radio and pairing

- RF variant: 2.4 GHz IEEE 802.15.4 network with the pump as coordinator and the transmitter as end node. Five channels at 2420/2435/2450/2465/2480 MHz. Range up to 6 feet (1.8 m). No BLE and no SAKE.
- Bluetooth variant: BLE 2.4 GHz link to a 770G or 780G pump. Pump side uses SAKE on the 700-series generation.
- Transmitter stores pairing state. Re-pairing requires removing the device on the pump.

## Data and services

- CGM data and History and Trace diagnostics on the Bluetooth transmitter.
- Pump or app reads sensor glucose, calibration status, battery and diagnostics.
- HATS on transmitter exposes diagnostic trace pages.

## Open-source support

- CareLink followers read uploaded data.
- No verified direct open driver from OpenMinimed for this transmitter.

## Sources

- [Medtronic CGM compatibility chart](https://www.medtronic-diabetes.com.au/cgm-compatibility)
- [Medtronic sensor communication page](https://www.minimed.com/en-us/support/product-support/sensors/sensor-communication)
- [Guardian Link 3 RF transmitter user guide](https://www.minimed.com/content/dam/documents/en-us/Guardian-Link-3-Transmitter-User-Guide.pdf.coredownload.inline.pdf)
- [Guardian Link 3 Bluetooth transmitter user guide](https://www.minimed.com/content/dam/documents/en-us/Guardian-Link-3-Transmitter-with-MiniMed-770G-User-Guide.pdf.coredownload.inline.pdf)
- [FDA 770G SSED P160017S076](https://www.accessdata.fda.gov/cdrh_docs/pdf16/P160017S076B.pdf)
- [NCC RF report for Bluetooth MMT-7911](https://fccid.io/m/c7d09061c8cc79233e6ca2c916423b4b7bb7822a3874aae602df37c337e2cfef.pdf)

See [Device overview](../../device_overview.md), [Guardian 3](../sensors/guardian-3.md), [Guardian Connect](guardian-connect.md).
