# Device overview

This page maps Medtronic MiniMed pumps, sensors, transmitters, apps and accessories. Each row links to a dedicated page.

![MiniMed 780G pump](devices/pumps/images/780g-pump.jpg)

_MiniMed 780G pump. Photo by Deepsnowi80, Wikimedia Commons, CC BY-SA 4.0._

## Pumps

| Family | Models | Transport | Security | Sensor | Page |
|---|---|---|---|---|---|
| Paradigm 5xx/7xx | 512, 515, 522, 523, 712, 715, 722, 723 and variants | Sub-GHz RF 868/916 MHz through RileyLink or meter bridge | Legacy RF protocol, no BLE SAKE | Enlite | [Paradigm](devices/pumps/paradigm.md) |
| Paradigm Veo | 554, 754 | Sub-GHz RF 868/916 MHz | Same RF generation | Enlite | [Paradigm Veo](devices/pumps/paradigm-veo.md) |
| 530G | 530G | Legacy RF generation; see device page | Legacy RF pairing details not public | Enlite generation | [600-series](devices/pumps/530g-630g-640g-670g.md) |
| 630G / 640G / 670G | 630G, 640G, 670G | 600-series NGP; 2.4 GHz IEEE 802.15.4 proprietary RF (Tel-D in FDA 770G SSED); no Bluetooth/BLE; Contour Next Link 2.4 meter/upload bridge with remote bolus | 600-series proprietary RF pairing and key handling not publicly documented | Guardian Link 3 RF / Enlite generation | [600-series](devices/pumps/530g-630g-640g-670g.md) |
| 720G | 720G | BLE 2.4 GHz, SAKE | BLE SAKE | Guardian Link 3 | [720G and 740G](devices/pumps/720g-740g.md) |
| 740G | MMT-1812, MMT-1862 | BLE 2.4 GHz, SAKE | BLE SAKE | Guardian 3; Guardian 4 compatibility unverified by model and region | [720G and 740G](devices/pumps/720g-740g.md) |
| 770G | MMT-1880 | BLE 2.4 GHz, SAKE | BLE SAKE | Guardian Link 3 | [770G and 780G](devices/pumps/770g-780g.md) |
| 780G | MMT-1885 reported | BLE 2.4 GHz, SAKE | BLE SAKE | Guardian 4, Simplera Sync, Instinct | [770G and 780G](devices/pumps/770g-780g.md) |
| Flex / Fit | Flex, MMT-8099 reported | BLE 2.4 GHz, TLS 1.3 | ECDH, certificates, passkey, no SAKE | NFC-started sensor | [Flex and Fit](devices/pumps/flex-fit.md) |

## Sensors and transmitters

| Device | Type | Transport | Compatible with | Page |
|---|---|---|---|---|
| Enlite sensor and transmitter | Sensor and transmitter | Sub-GHz RF 868/916 MHz | Paradigm 5xx/7xx, Veo | [Enlite](devices/sensors/enlite.md) |
| Guardian 2 Link transmitter | Transmitter, MMT-7775 | 2.4 GHz RF generation | Enlite sensor, 640G and some Enlite systems | [Guardian 2 Link](devices/transmitters/guardian-2-link.md) |
| Guardian 3 sensor | Sensor, MMT-7020 | Connects to Guardian Link 3 | 600-series and 700-series pumps | [Guardian 3](devices/sensors/guardian-3.md) |
| Guardian Link 3 (RF) | Transmitter, MMT-7811; kit MMT-7810 / MMT-7810W1 | 2.4 GHz IEEE 802.15.4 proprietary RF (Tel-D in FDA 770G SSED) | Guardian Sensor 3; 630G/640G/670G | [Guardian Link 3](devices/transmitters/guardian-link-3.md) |
| Bluetooth Guardian Link 3 | Transmitter, MMT-7911 / MMT-7911W5; kit MMT-7910 | BLE 2.4 GHz | Guardian Sensor 3; 770G/780G only | [Guardian Link 3](devices/transmitters/guardian-link-3.md) |
| Guardian 4 sensor | Sensor, MMT-7040 | Connects to Guardian 4 transmitter | 770G/780G; 740G unverified | [Guardian 4](devices/sensors/guardian-4.md) |
| Guardian 4 transmitter | Transmitter, MMT-7841 grey and orange variants | BLE 2.4 GHz | Guardian 4 sensor, pump or standalone | [Guardian 4 transmitter](devices/transmitters/guardian-4-transmitter.md) |
| Guardian Connect | Standalone Guardian Sensor 3 and MMT-7821 transmitter | BLE 4.0 to Guardian Connect app | Standalone CGM, not a pump | [Guardian Connect](devices/transmitters/guardian-connect.md) |
| Simplera | All-in-one disposable sensor | BLE to Simplera app | Standalone CGM | [Simplera](devices/sensors/simplera.md) |
| Simplera Sync | All-in-one disposable sensor | BLE to pump | 780G | [Simplera Sync](devices/sensors/simplera-sync.md) |
| Instinct | Abbott-made sensor | NFC start through new MiniMed app, then pump link | MiniMed Flex; earlier 780G interface 1.3 report unverified | [Instinct](devices/sensors/instinct.md) |

## Apps

| App | Platform | Role | Page |
|---|---|---|---|
| MiniMed Mobile | Android, iOS | 700-series pump companion, CareLink upload, FOTA relay | [MiniMed Mobile](devices/apps/minimed-mobile.md) |
| Guardian app | Android, iOS | Standalone Guardian transmitter companion | [Guardian app](devices/apps/guardian-app.md) |
| Guardian Connect app | Android, iOS | Older standalone Guardian Connect app | [Guardian Connect app](devices/apps/guardian-connect-app.md) |
| Simplera app | Android, iOS | Simplera standalone CGM app | [Simplera app](devices/apps/simplera-app.md) |
| New MiniMed app | Android, iOS | Flex pump and Instinct sensor app | [New MiniMed app](devices/apps/minimed-instinct.md) |
| CareLink Uploader | Windows | Desktop pump uploader | [CareLink Uploader](devices/apps/carelink-uploader.md) |

## Accessories

| Accessory | Role | Page |
|---|---|---|
| Contour Next Link 2.4 | USB radio bridge, meter and remote bolus remote for 600-series pumps | [Contour Next Link 2.4](devices/accessories/contour-next-link.md) |
| Accu-Chek Guide Link | BLE blood glucose meter paired to pumps | [Accu-Chek Guide Link](devices/accessories/accu-chek-guide-link.md) |
| CareLink USB adapter | Blue USB BLE adapter for pump CareLink upload | [CareLink USB adapter](devices/accessories/carelink-usb.md) |
| PebbleOS MiniMed fork | Smartwatch direct BLE link to 780G | [PebbleOS](devices/accessories/pebbleos.md) |
| Med-Link v3/v4/v5/v6 | Remote key fob for Veo 754 and Paradigm 722 | [Med-Link](devices/accessories/med-link.md) |
| RileyLink, OrangeLink, claudelink | Sub-GHz to BLE bridge for 5xx/7xx pumps | [RileyLink-class bridges](devices/accessories/rileylink-orange-link.md) |

## Related pages

- [Ecosystem and related projects](ecosystem/related_projects.md)
- [APK inventory](devices/apps/apk_inventory.md)
- [Sources](sources.md)
- [GATT Streaming](protocols/gatt-streaming.md)
- [SAKE v1](protocols/sake.md)
- [SAKE v2](protocols/sake-v2.md)
- [SAKE permit verification](protocols/sake-permits.md)
- [SAKE key databases](protocols/key_databases.md)
