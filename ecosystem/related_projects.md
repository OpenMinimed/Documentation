# Related projects and ecosystem

Open-source and community projects that document, read or talk to Medtronic MiniMed devices.

## OpenMinimed

| Repository | What it holds | Status |
|---|---|---|
| [Documentation](https://github.com/OpenMinimed/Documentation) | Public device and protocol documentation | Active |
| PythonSake | SAKE v1 and v2 research, key database tooling, emulation harness | Active |
| JavaSake | Java SAKE implementation | Active |
| PythonPumpConnector | Python pump reader over BLE | Active |
| JavaPumpConnector | Java pump connector port | Active |
| NativeSakeTests | Native SAKE tests | Active |
| SakeLibraryRE | Reverse engineering of Medtronic SAKE library | Active |
| FridaScripts | Frida hooks for Medtronic apps | Active |
| JadxProjects | Decompiled Medtronic app projects | Active |
| MedtronicGattLibrary | Cleaned GATT message parsing library | Active |
| PebbleOS | [PebbleOS](https://github.com/OpenMinimed/PebbleOS) fork with direct MiniMed pump link | Active |

## sarunia

| Repository | What it holds |
|---|---|
| [Med-Link-v3](https://github.com/sarunia/Med-Link-v3) | Remote key fob for Medtronic Veo 754 and Paradigm 722 with display, BLE, Android app. Bolus, suspend/resume, status, CGM history and bolus history |
| [Med-Link-v4](https://github.com/sarunia/Med-Link-v4) | Displayless version controlled through Android app |
| [Med-Link-v5](https://github.com/sarunia/Med-Link-v5) | Small remote for Veo 754 firmware 3.1E and other models |
| [Med-Link-v6-prototype](https://github.com/sarunia/Med-Link-v6-prototype) | STM32L432KC Nucleo, RFM95W and HM-19 prototype |
| [Enlite-receiver-sniffer](https://github.com/sarunia/Enlite-receiver-sniffer) | Enlite transmitter sniffer and decoder for 868/916 MHz |
| [Symulator-nadajnika-Enlite](https://github.com/sarunia/Symulator-nadajnika-Enlite) | Enlite transmitter simulator for Veo 754 firmware 3.1E |
| [MinimedCGMtransmitterSimulator](https://github.com/sarunia/MinimedCGMtransmitterSimulator) | Early GL3 transmitter simulator for 740G |
| CGM-for-pump-740G | Cypress CGM simulator for 740G, early development |

Med-Link v3 and v5 are the main references for the Veo and 722 remote key fob protocol. See [Med-Link page](../devices/accessories/med-link.md).

## Other open-source projects

| Project | Device coverage | Transport | Notes |
|---|---|---|---|
| [LoopKit/MinimedKit](https://github.com/LoopKit/MinimedKit) | Paradigm 5xx/7xx | RileyLink RF | Pump manager for Loop, read and control |
| [LoopKit/mdtsim](https://github.com/LoopKit/mdtsim) | Paradigm pumps | Simulated RileyLink | Simulator for uncertain delivery, 4b6b, CRC-8, history pages |
| [ps2/minimed_rf](https://github.com/ps2/minimed_rf) | Pump, Enlite, MySentry | 916.5 MHz ASK/OOK SDR | 4b6b encoding and packet decoding |
| [ps2/rtlmm](https://github.com/ps2/rtlmm) | MiniMed RF | RTLSDR | RF packet sniffer |
| [jaylagorio/MinimedTeardown](https://github.com/jaylagorio/MinimedTeardown) | Paradigm 722, MMT-512NA | Hardware teardown | Chip photos, firmware storage investigation |
| [pazaan/decoding-contour-next-link](https://github.com/pazaan/decoding-contour-next-link) | Contour Next Link 2.4 | USB | Pump and sensor history through meter bridge |
| [pazaan/decocare](https://github.com/pazaan/decocare) | 5xx/7xx pumps | CareLink USB and RileyLink | Older Python pump library |
| [ondrej1024/ddguard](https://github.com/ondrej1024/ddguard) | 640G/670G | Contour Next Link 2.4 | Remote monitor via gateway |
| [ondrej1024/m5-minimed-monitor](https://github.com/ondrej1024/m5-minimed-monitor) | 770G/780G | CareLink cloud | M5Stack monitor |
| [nightscout/minimed-connect-to-nightscout](https://github.com/nightscout/minimed-connect-to-nightscout) | CareLink uploads | CareLink | Deprecated, use nightscout-connect |
| [lightswitch2159/claudelink](https://github.com/lightswitch2159/claudelink) | 722 and compatible pumps | 916 MHz RFM69, BLE | RileyLink-compatible bridge on nRF52840 |
| [pazaan/Orangelink-Firmware](https://github.com/pazaan/Orangelink-Firmware) | 916/868 MHz pumps | RFM69, BLE | RileyLink-compatible firmware |
| [RileyLink](https://github.com/ps2/rileylink) | 916 MHz pumps | CC1110, BLE | Original bridge hardware and firmware |
| [EvgeniyKrasnyanskiy/MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client) | Guardian Connect MMT-7821, Enlite, Guardian Sensor 3 | BLE | Offline Android client, GPL-3.0. Private GATT service and AES-CTR/HMAC-SHA256 handshake matching official Guardian Connect app 3.2.0 to 4.3.0. Not hardware-verified by OpenMinimed. See [MMT7821-Client](../devices/apps/mmt7821-client.md) |
| GlycemicGPT / Lumose | 740G/780G, Guardian | BLE SAKE, CareLink | Android app, CareLink follower |
| PebbleOS fork | 780G | BLE SAKE | Direct pump to watch link, Dual mode |
| xDrip+ CareLink follower | CareLink accounts | HTTPS | Read-only cloud follower |

## Device coverage summary

- Paradigm 5xx/7xx, Veo: RF 868/916 MHz through RileyLink-class bridge, Med-Link remote, Contour Next Link 2.4 for 600-series
- 530G/630G/640G/670G: Contour Next Link 2.4, CareLink Uploader, no direct open phone BLE driver known
- 720G/740G/770G/780G: BLE SAKE, CareLink cloud, OpenMinimed connectors
- Flex: BLE TLS 1.3 and certificates, new app, research in progress
- Guardian 3 and 4: BLE SAKE, pump or standalone transmitter. Guardian Connect MMT-7821 also has a third-party direct BLE Android client, MMT7821-Client
- Simplera: standalone SAKE v2 sensor link, BLE GATT layout open. Simplera Sync: pump sensor, protocol open
- Instinct: NFC start through new MiniMed app

## Related

- [Device overview](../device_overview.md)
- [Med-Link](../devices/accessories/med-link.md)
- [Paradigm](../devices/pumps/paradigm.md)
- [Paradigm Veo](../devices/pumps/paradigm-veo.md)
