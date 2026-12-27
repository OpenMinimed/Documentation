# SAKE Key databases

Medtronic uses "key databases" to initialize a SAKE server and client.

The published databases below cover the MiniMed Mobile app to pump link and the Guardian app to sensor link. The Guardian app key for Guardian 4 to phone is available. The pump to CGM key database, for example pump to Guardian 4 or pump to Simplera, is not published yet.

Key databases are shared across unrelated devices of the same model family. They are not per-device keys.

> [!NOTE]
> The databases published below are intentionally public OpenMinimed research values. They are an explicit exception to the no-key-material rule; do not add unpublished key dumps without a separate decision.

## Database Format

| Field (bytes) | Name |
| :---  | :--- |
| 0-3 | CRC32 |
| 4 | Local device type |
| 5 | Number of static keys |
| 6  - end | Static keys | 

## Static Keys

| Field (bytes) | Name |
| :---  | :--- |
| 0 | remote device type |
| 1-16 | derivation_key |
| 17-32| handshake_auth_key |
| 33-48| permit_decrypt_key |
| 49-64| permit_auth_key |
| 65-80| handshake_payload |

## Device types

Data is from the [SAKE reversing project](https://github.com/OpenMinimed/GhidraProjects), mainly the function at <code>0x0001dcf0</code>. There was a small update to this list in the Guardian app, which is highlighted in *italic*.

| ID | Name |
| :---  | :--- |
| 1 | Insulin Pump |
| 2 | Glucose Sensor |
| 3 | Blood Glucose Meter (Medtronic's [re-pairing guide](https://www.medtronic.com/content/dam/medtronic-wide/public/canada/products/diabetes/post-software-update-re-pairing-guide.pdf) lists Accu-Chek meters as able to sync with the pump) |
| 4 | Mobile Application  / *Secondary Display* |
| 5 | CareLink Upload Application|
| 6 | Firmware Update Application |
| 7 | Diagnostic Application |
| 8 | *Primary Display* | 


## Dumped Key DBs


### Mobile Application (MiniMed Mobile) <-> Insulin Pump

<code>
f75995e7 04 01 01 1bc1bf7cbf36fa1e2367d795ff092119 03da6afbe986b650f14179c0e6852e0c e393781078ffc6f51919e2eaefbde69b 8eca21e41ab59b881a0bea0286ea91dc 7582a86a714e1737f558f0d66dc1895c
</code>


### Primary Display (Guardian app) <-> Glucose Sensor (Guardian 4 to phone)

<code>
5fe59283 08 01 02 30f0b50df613f2e429c8c5e8713854ad d1a69b837235a3e974304d8055ccb397 838b90823c73236d6a83dcc9db3a2a93 9ff16145ca4169ef93a7fa39b20962b0 5e57413bff8b3d61fce0dfef2c43b326
</code>

### Probably a development key between Mobile Application (MiniMed Mobile) <-> Insulin Pump

Found hardcoded in MiniMed Mobile v1.2.1 (class com.medtronic.minimed.ngpsdk.connect.a) by @drfubar.
This key database appears in at least 19 APKs, in the MiniMedMobile and FOTA Updater apps (probably a branch of MiniMed Mobile).

<code>
c2cdfdd1 04 01 01 fce36ed66ef21def3b0763975494b239 038ebe8606f79a9bf00d9f11b6db04c7 c0434787cbf00d5476289c22288e2105 ae40e01391837f9476fa5003895c5a1a fe35662a2a6211826af016eebe30e4ba
</code>