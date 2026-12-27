# New MiniMed app (Instinct and Flex)

Medtronic's new-generation MiniMed app for the MiniMed Flex pump and Instinct, Simplera Sync and Guardian 4 sensors. Display name on iOS is "MiniMed". Package and bundle id `com.minimed.diabetes.instinct.us`.

Evidence: decompiled Android 1.2.1 and static study of iOS 1.3.1 (build 208).

## Role

- Pairs with MiniMed Flex pump over BLE TLS with certificates and passkey.
- Starts Instinct and Simplera Sync sensors over NFC. Supports Guardian 4 through the pump.
- Delivers insulin from the phone: remote bolus, basal patterns, temp basal, temp target, suspend/resume and infusion-set fill.
- Uses Channel3 and MTS for pump communication.
- Replaces SAKE with TLS 1.3 and ECDH.

## Architecture

- Flutter and Dart UI, native platform layers and native C/C++ libraries.
- Uses the Medtronic GATT stream protocol and TLS for pump communication.
- TLS and crypto run in native libraries. iOS uses wolfSSL with TLS 1.3 AES-128-GCM.
- MTS (Message Transfer Service) carries protobuf `ccmp` messages over a secure GATT client. MTS0/MTS1/MTS2 instances are present; MTS2 carries FOTA.

## Pairing

- Sensor: NFC activation returns sensor BLE address and pairing PIN for the pump. The phone never talks BLE to the sensor; the pump owns the sensor link.
- Pump: BLE bonding, ECDH key agreement, TLS 1.3 over GATT with mutual certificate authentication and passkey.
- Mobile enrollment uses Apple App Attest/DeviceCheck on iOS; pump certificates are enrolled through Medtronic cloud services.

## Open work

- Channel3 and MTS message model incomplete.
- GATT stream wire layout inferred.
- Certificate enrollment schema and passkey details open.
- Instinct compatibility outside MiniMed Flex is unverified; earlier 780G interface 1.3 reports need confirmation.
- No verified open driver for Flex pump.

## Related private documentation

Detailed app reversing, pairing, TLS, certificate and security analysis is in the private [Flex app overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/overview.md), [Flex pairing and handshake](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/pairing-and-handshake.md) and [Flex app security](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/flex-app/app-security.md).

See [Device overview](../../device_overview.md), [Flex and Fit](../pumps/flex-fit.md), [Instinct](../sensors/instinct.md).
