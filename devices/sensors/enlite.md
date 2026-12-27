# Enlite sensor and transmitter

Enlite is the CGM generation used with Paradigm 5xx/7xx and Veo pumps. It uses sub-GHz RF, not BLE.

## Variants

- Enlite sensor and Enlite transmitter.
- MiniLink transmitter naming appears in older Medtronic documentation.
- Guardian 2 Link, MMT-7775, is the Enlite-only transmitter generation used with 640G and some other Enlite systems. See [Guardian 2 Link](../transmitters/guardian-2-link.md).

## Radio and protocol

- 868 MHz in Europe and 915/916 MHz in US.
- ASK/OOK style RF with 4b6b encoding in the older MiniMed generation.
- Enlite transmitter sends the last 40 minutes of sensor data in each packet, 8 previous values plus current.
- Sequence number runs from `0x00` to `0x71`; low bit indicates first or repeated transmission.
- ISIG factor is fixed at factory.

## Open-source support

- sarunia/Enlite-receiver-sniffer decodes Enlite packets on Med-Link hardware.
- sarunia/Symulator-nadajnika-Enlite simulates an Enlite transmitter for Veo 754 firmware 3.1E using STM8 and RFM69HCW 868 MHz.
- LoopKit MinimedKit reads Enlite CGM through RileyLink in some Paradigm setups.

See [Device overview](../../device_overview.md), [Paradigm](../pumps/paradigm.md), [Paradigm Veo](../pumps/paradigm-veo.md), [RileyLink-class bridges](../accessories/rileylink-orange-link.md).
