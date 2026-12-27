# Paradigm Veo

MiniMed Paradigm Veo pump family, 554 and 754 models. Uses sub-GHz RF and supports the Med-Link remote key fob.

## Variants

| Model | Notes |
|---|---|
| Paradigm Veo 554 | 5xx/Veo generation |
| Paradigm Veo 754 | 7xx/Veo generation, firmware 3.1E reported |

Firmware version 3.1E is mentioned in Med-Link v5 documentation.

## Radio

- 868 MHz in Europe and 916 MHz in US.
- No BLE phone link. Requires RileyLink-class bridge or Med-Link remote.
- Enlite CGM sensor and transmitter.

## Remote key fob protocol

Sarunia Med-Link projects document a remote key fob for Veo 754 and Paradigm 722:

- Med-Link v3: remote with display and Polish menu. Bolus, suspend/resume, pump status, CGM history and bolus history. BLE module talks to Android app.
- Med-Link v4: displayless version controlled through Android app.
- Med-Link v5: small remote for Veo 754 firmware 3.1E and other models.
- Med-Link v6: STM32L432KC Nucleo, RFM95W and HM-19 prototype.

See [Med-Link](../accessories/med-link.md).

## CGM

- Enlite sensor, 868/915 MHz.
- Public sources list Enlite with Guardian 2 Link and MiniLink transmitters for Paradigm Veo. Medtronic's 780G compatibility chart does not list Veo. Verify by region and firmware.
- Guardian 2 Link MMT-7775 is Enlite-only. It is not compatible with Guardian Sensor 3. Guardian Link 3 is Guardian Sensor 3-only.
- Enlite transmitter simulator by sarunia for Veo 754 firmware 3.1E uses STM8 and RFM69HCW 868 MHz.
- Enlite sniffer firmware decodes transmitter packets.

Source: [Medtronic Diabetes product compatibility chart](https://hcp.medtronic-diabetes.com.au/sites/default/files/compatibility_chart_780g.pdf).

## Open-source support

- LoopKit MinimedKit and AndroidAPS through RileyLink.
- sarunia Med-Link, Enlite sniffer and Enlite simulator.
- ps2/minimed_rf and rtlmm.

## Documentation status

Known: RF transport, Enlite CGM, Med-Link remote protocol notes, RileyLink ecosystem.

Unknown: firmware update method and downgrade, exact Veo command variations, remote protocol full opcode list.

See [Paradigm](paradigm.md), [Enlite](../sensors/enlite.md), [Med-Link](../accessories/med-link.md).
