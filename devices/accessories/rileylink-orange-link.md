# RileyLink-class bridges

Sub-GHz to BLE bridges for older Medtronic pumps.

## Devices

- RileyLink by ps2 and community: CC1110 radio plus BLE.
- OrangeLink firmware by pazaan and forks.
- claudelink by lightswitch2159: nRF52840 with RFM69HCW at 916 MHz, NCS/Zephyr port of OrangeLink.
- Med-Link v3/v4/v5: remote and bridge for Veo and 722.
- Gnarl and other ESP32-based bridges mentioned in community.

## Protocol

- Medtronic pumps use 868 MHz in Europe and 916 MHz in US.
- 916.5 MHz ASK/OOK, 16 kBaud, 4b6b line coding, CRC-8 framing.
- Bridge speaks RileyLink `subg_rfspy` protocol over BLE to phone.
- claudelink verified against real MiniMed 722 with AndroidAPS reading model, settings and history.
- Some bridges support both pump control and CGM receive.

## Firmware and safety

- claudelink README warns bench and test hardware only. RF bit flips can change pump behavior.
- Only 916 MHz is supported in claudelink; 868 MHz requires different hardware.
- OrangeLink original supported multiple bands.

## Open-source links

- [ps2/minimed_rf](https://github.com/ps2/minimed_rf)
- [ps2/rtlmm](https://github.com/ps2/rtlmm)
- [ps2/rileylink](https://github.com/ps2/rileylink)
- [pazaan/Orangelink-Firmware](https://github.com/pazaan/Orangelink-Firmware)
- [lightswitch2159/claudelink](https://github.com/lightswitch2159/claudelink)
- [LoopKit/MinimedKit](https://github.com/LoopKit/MinimedKit)
- [LoopKit/mdtsim](https://github.com/LoopKit/mdtsim)

See [Device overview](../../device_overview.md), [Paradigm](../pumps/paradigm.md), [Paradigm Veo](../pumps/paradigm-veo.md), [Med-Link](med-link.md).
