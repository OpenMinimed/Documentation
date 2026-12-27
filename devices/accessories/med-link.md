# Med-Link remote key fob

Open-source remote key fob for Medtronic Paradigm Veo 754 and Paradigm 722, by sarunia.

## Variants

| Version | Description |
|---|---|
| Med-Link v3 | Remote with display and Polish menu. Controls bolus, suspend/resume, reads pump status, CGM history and bolus history. Built-in BLE module works with Android app. |
| Med-Link v4 | Displayless and buttonless version controlled from Android app |
| Med-Link v5 | Small remote for Veo 754 firmware 3.1E and other models |
| Med-Link v6 prototype | STM32L432KC Nucleo, RFM95W and HM-19 prototype |

## Protocol

- Sub-GHz RF link to Veo 754 and Paradigm 722, 868 MHz in Europe and 916 MHz in US.
- Remote acts as pump key fob: bolus, suspend, resume, status, CGM history, bolus history.
- BLE module forwards commands to Android app `Med-Link User`.
- Med-Link v5 targets Veo 754 firmware 3.1E.
- Med-Link v3/v4 documentation includes flashing and Bluetooth configuration firmware.

## Hardware

- Med-Link v6 prototype uses STM32L432KC, RFM95W LoRa/FSK transceiver and HM-19 BLE module.
- Enlite sniffer firmware can run on Med-Link v3/v4/v5 to decode Enlite transmitter packets.

## Open-source links

- [Med-Link-v3](https://github.com/sarunia/Med-Link-v3)
- [Med-Link-v4](https://github.com/sarunia/Med-Link-v4)
- [Med-Link-v5](https://github.com/sarunia/Med-Link-v5)
- [Med-Link-v6-prototype](https://github.com/sarunia/Med-Link-v6-prototype)
- [Med-Link-User-PL](https://github.com/sarunia/Med-Link-User-PL)
- [Enlite-receiver-sniffer](https://github.com/sarunia/Enlite-receiver-sniffer)
- [Symulator-nadajnika-Enlite](https://github.com/sarunia/Symulator-nadajnika-Enlite)

## Open questions

- Full command and opcode list is in source code and Polish community documentation.
- Compatibility with other Paradigm firmware versions.
- Safety and regulatory status: experimental DIY remote, not Medtronic approved.

See [Device overview](../../device_overview.md), [Paradigm Veo](../pumps/paradigm-veo.md), [Paradigm](../pumps/paradigm.md), [Enlite](../sensors/enlite.md).
