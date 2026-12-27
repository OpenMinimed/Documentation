# MiniMed Paradigm 5xx/7xx family

Older MiniMed pump generation using sub-GHz radio and wired or meter-bridged upload.

![MiniMed Paradigm pump](images/paradigm-pump.jpg)

_MiniMed Paradigm pump. Community photo from the OpenMinimed Discord._

## Variants

| Model | Notes |
|---|---|
| Paradigm 512, 515, 522, 523 | 5xx family, various regions and firmware |
| Paradigm 712, 715, 722, 723 | 7xx family |
| Paradigm 754 | See [Paradigm Veo](paradigm-veo.md) |
| MMT-512NA | Teardown example from jaylagorio/MinimedTeardown |

Model list varies by region. Verify label and firmware per pump.

## Radio and access

- Sub-GHz RF at 868 MHz in Europe and 916 MHz in US.
- Requires a RileyLink-class bridge, OrangeLink, claudelink or Med-Link for remote control.
- No direct BLE phone link in this generation. Contour Next Link 2.4 is used for 600-series upload, not Paradigm models.

## Protocol and security

- Legacy RF protocol using 4b6b line coding, packet framing and CRC-8.
- `ps2/minimed_rf` documents 916.5 MHz ASK/OOK, 16 kBaud, 4b6b encoding and packet decoding.
- LoopKit MinimedKit implements pump command protocol through RileyLink.
- Firmware update and service paths are not publicly documented in detail.

## CGM

- Enlite sensor through Enlite transmitter on 868/915 MHz.
- MySentry remote monitor also uses this RF generation.
- See [Enlite](../sensors/enlite.md).

## Hardware

- Paradigm 722 teardown by jaylagorio shows H8/3067, PIC microcontrollers, flash and SRAM, and motor board structure.
- MMT-512NA shows PIC16C63A, AMD flash, NanoAmp SRAM, Sipex EL lamp driver and Maxim charge pump.

## Open-source support

- LoopKit MinimedKit: read and control through RileyLink.
- LoopKit mdtsim: pump simulator.
- AndroidAPS Medtronic pump driver: 511 to 754 through RileyLink.
- ps2/minimed_rf and rtlmm: RF decoding.
- sarunia Med-Link v3/v4/v5: remote key fob for Veo and 722.
- pazaan/decocare, decoding-contour-next-link.

## Evidence and unknowns

- RF encoding and command layer are documented in open-source projects.
- Exact firmware versions, per-model command differences and update methods remain open.
- See [Med-Link](../accessories/med-link.md) and [RileyLink-class bridges](../accessories/rileylink-orange-link.md).
