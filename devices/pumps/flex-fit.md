# MiniMed Flex and Fit

New-generation MiniMed pump family with a new app, new security stack and remote insulin delivery.

## Flex

| Field | Value |
|---|---|
| Model | MMT-8062, MMT-8063, MMT-8162, MMT-8163 reported; earlier MMT-8099 report unverified |
| App | New MiniMed app for MiniMed Flex, Android package `com.minimed.diabetes.instinct.us`, Android 1.2.1 and iOS 1.3.1 build 208 |
| Security | ECDH P-256, TLS 1.3 (AES-128-GCM) over GATT, mutual X.509 certificates, passkey |
| Transport | BLE 2.4 GHz, Medtronic GATT stream protocol |
| Sensor | Instinct, Simplera Sync and Guardian 4 support |
| Features | Remote bolus, basal patterns, temp basal, temp target, suspend/resume, infusion-set fill, FOTA, cloud certificate enrollment |

### Protocol

- No SAKE. Uses TLS 1.3 over GATT.
- New app has two pairing paths: NFC sensor pairing with 4 to 6 digit passcode, and BLE pump pairing with TLS and certificates.
- Uses MTS (Message Transfer Service) over a secure GATT client, with protobuf `ccmp` messages and real-time Channel3 events. Wire details remain open research.
- The pump data model still uses the IDD/IDS service family, with RACP and interface-version fields read through PnP ID.

### Open protocol work

- Channel3 message model and MTS mapping are not fully recovered.
- Flex BLE protocol work is separate and likely does not share code with 780G.
- No verified open driver or direct CGM reading or pump control outside the Medtronic app yet.

## Fit

- No public technical detail, repository or hardware evidence.
- Treat as unknown until hardware, app or protocol evidence appears.

## Related private documentation

Detailed Flex app, TLS pairing, security, Channel3 and GATT stream library internals are in the private [Flex app overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/overview.md), [Flex pairing and handshake](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/pairing-and-handshake.md) and [Flex pump notes](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/devices/flex-pump.md).

See [Device overview](../../device_overview.md), [New MiniMed app](../apps/minimed-instinct.md), [Instinct](../sensors/instinct.md).
