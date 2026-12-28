# MMT7821-Client

Third-party open-source Android app for direct Bluetooth Low Energy communication with the Medtronic Guardian Connect transmitter (MMT-7821). It runs offline and does not use CareLink or a Medtronic app.

Main source: [EvgeniyKrasnyanskiy/MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client). Evidence on this page is `code-read` from commit `50aec93` (tag `v1.17.2`, 2026-11-25) and from decompiled official Guardian Connect APKs: EU versions 3.2.0, 3.3.0, 3.3.1, 3.4.0, 3.4.1, 3.4.3 and 3.5.0, and US versions 4.1.0, 4.1.1 and 4.3.0. All checked official versions contain the same private service UUIDs, protocol flow, crypto primitives and fixed `MASTER_KEY` constant as MMT7821-Client. OpenMinimed has not verified this app or its protocol on hardware.

## Scope

- Project: MMT7821-Client, Android package `com.openmedtronic.guardian`, version 1.17.2, GPL-3.0.
- Author: Evgeniy Krasnyanskiy. Not affiliated with Medtronic or OpenMinimed.
- Target transmitter: Guardian Connect MMT-7821.
- Sensors listed by the project: Enlite MMT-7008 and Guardian Sensor 3 MMT-7020.
- Android API 26 to 34, Java, foreground BLE service, local storage, no cloud upload.
- Project warning: not a medical device. Use a blood glucose meter for treatment decisions.

Medtronic product documentation links sensor support to transmitter product code. The compatibility chart says `7821-Lxx` codes (including the letter L) work only with Guardian Sensor 3. The Guardian Connect user guide lists both an Enlite system and a Guardian Sensor 3 system with the MMT-7821 / MMT-7821L transmitter. See [Guardian Connect](../transmitters/guardian-connect.md) and [Guardian 3](../sensors/guardian-3.md).

## App features

- Direct BLE GATT client with serialized operation queue.
- Session handshake, challenge response, time sync and CRC-16 check.
- Live 5-minute glucose, glucose unit switch (mg/dL and mmol/L), trend rate and status words.
- 2-hour warm-up countdown, calibration entry, calibration status, sensor life and battery display.
- Automatic backfill request when the measurement counter has a gap.
- Optional local xDrip+ / AndroidAPS broadcast using the `com.eveningoutpost.dexdrip.BgEstimate` intent.
- Local alarms, snooze, home screen widget, 24-hour app log and SiDiary CSV export.
- Local therapy entries (insulin and carbohydrates) are stored with glucose history. They are not sent to the transmitter.

## Pairing behavior

The project instructions differ from normal Android BLE use:

- Do not pair the transmitter in Android system Bluetooth settings. Pairing is done inside the app.
- Detach the transmitter from the sensor before initial pairing. The project says the transmitter locks key changes while a sensor is attached and returns GATT status `134` (`0x86`).
- Put the transmitter on the charger for 10 to 15 seconds, remove it, and wait for the green LED flash.
- Scan matches a factory name that starts with `GT` followed by digits, optionally with a final letter, or use a manual MAC address.
- The app requests MTU 512, enables the CCCDs and writes 9 zero bytes to the Non-Critical Operations characteristic to start communication.

The GATT status `134` lock and charger reset are app instructions. They are not confirmed in Medtronic documentation on this page.

## GATT service

The app uses a private 128-bit service, not Bluetooth SIG CGMS (`0x181F`):

- Service: `b0202e40-008b-11e3-a5f3-0002a5d5c51b`.

| UUID | Name in app | Properties | Use |
|---|---|---|---|
| `d8b8f120-008b-11e3-bda3-0002a5d5c51b` | Non-Critical Operations | Write | Start communication: 9 zero bytes (`0x00` opcode) |
| `cfba6400-008b-11e3-86e6-0002a5d5c51b` | Start Comms Response | Indicate | Session flags. Byte 9 is re-pairing required; byte 10 is app security enabled |
| `f53cbf20-008b-11e3-9a50-0002a5d5c51b` | Critical Operations | Write, Indicate | Pairing, challenge, command ACK, calibration, sensor configuration, time sync and backfill request |
| `b541f660-008b-11e3-8a33-0002a5d5c51b` | Measurement Ready | Indicate | 20 bytes: header, CRC and 16-byte IV |
| `b85550e0-008b-11e3-ac4e-0002a5d5c51b` | Measurement Data | Read | 10-byte header and encrypted measurement record |
| `c52160c0-008b-11e3-9fe8-0002a5d5c51b` | Calibration Status Ready | Indicate | 20 bytes: header, CRC and 16-byte IV |
| `c8e5bbc0-008b-11e3-a1f7-0002a5d5c51b` | Calibration Status Data | Read | 10-byte header and encrypted calibration status |
| `bd771900-008b-11e3-b42a-0002a5d5c51b` | Backfill Ready | Indicate | 20 bytes: header, CRC and 16-byte IV |
| `c139ed60-008b-11e3-a001-0002a5d5c51b` | Backfill Data | Read | 10-byte header and encrypted history records |
| `b3f0db00-c81d-11e3-9c1a-0800200c9a66` | Sensor Connected State | Read, Indicate | First byte non-zero means sensor attached |
| `d3cb0a40-008b-11e3-8007-0002a5d5c51b` | Sensor Expiration | Indicate | First 4 bytes: u32 LE expiration or remaining time |
| `05528ad7-d2d2-39e3-2976-e7fa42dbed19` | Sensor Calibration Expiration | Indicate | First 4 bytes: u32 LE calibration expiration or remaining time |
| `0000180f-0000-1000-8000-00805f9b34fb` | Battery Service | Service | Standard Bluetooth SIG battery service |
| `00002a19-0000-1000-8000-00805f9b34fb` | Battery Level | Read, Notify | Battery percent, 0 to 100 |

The app enables indications on Critical Operations, Start Comms Response, Sensor Connected State, Sensor Expiration, Measurement Ready, Calibration Expiration, Calibration Status Ready and Backfill Ready, plus notifications on Battery Level. A zero battery value is ignored until the first non-zero reading.

## Security and crypto

The app implements its own session security. The repository contains the fixed 16-byte `MASTER_KEY` used by the protocol; the bytes are not copied here. The official Guardian Connect app contains the same fixed key as a `Collection<Byte>` of signed Java bytes in its constants class; the class name changes between app builds. This byte-list encoding is why a plain scan for the 16 raw key bytes does not find it in `classes.dex`.

- Each installation generates a random 16-byte `AppKey` and stores it as hex in app SharedPreferences.
- Crypto primitives: AES-128-CTR, HMAC-SHA256 and CRC-16/CCITT-FALSE (polynomial `0x1021`, initial value `0xFFFF`).
- Pairing is done with the fixed `MASTER_KEY`; later commands use the per-install `AppKey`.
- Payload decryption uses the `AppKey`. If the CRC fails, the client also tries `MASTER_KEY` and accepts that plaintext if its CRC matches.
- The app does not use Android BLE bonding for protocol security. All pairing and encryption are at the application layer.

### Pairing packet (`0x00`)

The client writes a 36-byte packet to Critical Operations:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Opcode `0x00` |
| 1 | 1 | Security level, `0x07` in the app (`GLUCOSE_AND_RATE_OF_CHANGE`) |
| 2 | 1 | Married / persistent flag, `0x01` |
| 3 | 1 | Security mode, `0x01` encrypted |
| 4 | 16 | Random IV |
| 20 | 16 | `AppKey` encrypted with `MASTER_KEY` using AES-128-CTR and the 16-byte IV |

The transmitter answers with a `0x02` challenge: opcode plus a 16-byte nonce. The client replies with a 33-byte `0x03` packet: opcode plus a 32-byte HMAC-SHA256. The HMAC input is the full preceding command packet (the 36-byte pairing packet for `0x00`) followed by the 16-byte nonce. For pairing commands the HMAC key is `MASTER_KEY`. For session commands (`0x04`, `0x05`, `0x06`, `0x08`) the HMAC key is `AppKey`.

`0x07` is the command ACK indication. For a time sync ACK with at least 9 bytes, the client reads bytes 5 to 8 as the transmitter clock in u32 LE seconds.

## Critical Operations opcodes

| Opcode | Direction | Payload | Meaning |
|---|---|---|---|
| `0x00` | Client write | 36 bytes | Initial security / pairing packet |
| `0x02` | Transmitter indicate | 1 + 16 bytes | Challenge with 16-byte nonce |
| `0x03` | Client write | 1 + 32 bytes | HMAC-SHA256 challenge response |
| `0x04` | Client write | 8 bytes | Calibration |
| `0x05` | Client write | 2 bytes | Sensor configuration |
| `0x06` | Client write | 9 bytes | Time sync |
| `0x07` | Transmitter indicate | variable | Command ACK |
| `0x08` | Client write | 9 bytes | Backfill request |

All multi-byte fields are little-endian.

### Calibration (`0x04`)

8-byte request:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Opcode `0x04` |
| 1 | 2 | u16 blood glucose in mg/dL |
| 3 | 4 | u32 transmitter epoch seconds |
| 7 | 1 | Flag byte, `0x00` |

The client computes transmitter time from the last time sync plus local elapsed seconds. The transmitter sends a challenge, then the client answers with `0x03` and waits for `0x07`. The calibration result arrives through the separate calibration status characteristics.

### Sensor configuration (`0x05`)

2-byte request: opcode `0x05` and one byte `isNew` (`0x01` new sensor, `0x00` existing sensor). The app automatically sends `0x01` when a measurement status bit `0x0001` (sensor configuration needed) is set. The public method also accepts `false` for existing sensor, but no automatic path was found for it in the reviewed code.

### Time sync (`0x06`)

9-byte request: opcode `0x06`, 4 zero bytes, then u32 LE Unix epoch seconds. After the challenge and `0x07` ACK, the client records the transmitter clock from ACK bytes 5 to 8. If no ACK arrives within 8 seconds, the app enters active monitoring anyway.

### Backfill request (`0x08`)

9-byte request: opcode `0x08`, u32 LE start counter, u32 LE end counter. The client sends it when a live measurement counter is more than 1 above the previous counter and the gap is at most 144 records. It waits 3 seconds after the new live measurement before sending the request.

## Measurement

### Ready indication

20-byte value:

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 2 | u16 | Header / flags. Test vectors have bit `0x8000` set |
| 2 | 2 | u16 | Expected CRC-16 over the decrypted payload |
| 4 | 16 | bytes | AES-CTR IV |

After the Ready indication, the client waits 500 ms, then reads Measurement Data. IV and Ready bytes are cached in SharedPreferences.

### Data characteristic

The Data value starts with a 10-byte header:

| Offset | Size | Type | Field |
|---|---|---|---|
| 0 | 2 | u16 | Header / flags |
| 2 | 4 | u32 | Measurement counter |
| 6 | 4 | u32 | Transmitter timestamp, seconds |
| 10 | n | bytes | Encrypted payload |

The client decrypts with `AppKey` and the IV from Measurement Ready, computes CRC-16 over the plaintext, and compares it with Ready bytes 2 to 3. On CRC mismatch it retries with `MASTER_KEY` and accepts the result if that CRC matches. A live payload is one 9-byte record.

### Decrypted 9-byte record

| Offset | Size | Type | Field in app |
|---|---|---|---|
| 0 | 1 | u8 | Not used |
| 1 | 1 | u8 | Logged as `sigType1` |
| 2 | 1 | u8 | Logged as `sigType2` |
| 3 | 2 | u16 | Glucose value in mg/dL. The client accepts 20 to 600 and uses it directly as mg/dL |
| 5 | 2 | u16 | Status bits |
| 7 | 2 | s16 | Trend value, divided by 100. `0x7FFF` or absolute value above 1000 means no trend |

The field at offset 3 is named `rawVal` in the code and sent as the xDrip `Raw` extra, but the app also uses it directly as sensor glucose in mg/dL. The exact meaning and units of the two `sigType` bytes and trend field are not documented in the repository.

The value `65535` at offset 3 is treated as a calibration/stabilization sentinel. During warm-up, calibration-required, sensor-error or sentinel states the app does not accept a new glucose value.

### Measurement status bits

| Bit | Meaning in app |
|---|---|
| `0x0001` | Sensor configuration needed. The app automatically sends configuration `0x05 0x01` |
| `0x0004` | Warm-up |
| `0x0100` | Calibration required |
| `0x0800` | Sensor error |
| `0x4000` | Calibration processing / pending |

Other bits are ignored by the app. The bit names above are app labels, not confirmed MMT-7821 field definitions.

## Calibration status

Calibration Status Ready is a 20-byte value in the same shape as Measurement Ready: header, expected CRC and IV in bytes 4 to 19. The client reads Calibration Status Data, strips its 10-byte header and decrypts the remaining bytes with the `AppKey` and the Ready IV. The handler does not check a CRC.

Decrypted fields read by the app:

| Offset | Size | Field |
|---|---|---|
| 2 | 2 | u16 glucose value in mg/dL |
| 4 | 1 | Status code |

Status codes in the app:

| Code | Meaning |
|---|---|
| `0` | Accepted |
| `1` | Rejected |
| `2` | Sensor error / change sensor |
| `3` | Not calculated (warm-up or not calculated) |
| other | Unknown |

The app also sets a calibration expiration of 6 hours after the first accepted calibration and 12 hours after later calibrations, unless the transmitter sends an earlier time through the calibration expiration characteristic.

## Backfill

Backfill Ready is a 20-byte value with header, expected CRC and IV in bytes 4 to 19. The client reads Backfill Data, strips the 10-byte header and decrypts with `AppKey` and the Backfill Ready IV. It checks CRC against Ready bytes 2 to 3 and falls back to `MASTER_KEY` if needed.

The plaintext is a sequence of 9-byte records in the same format as a live measurement. The client reads glucose from bytes 3 to 4 and trend from bytes 7 to 8. It anchors the last record to the timestamp in the data header. If that timestamp is above 1,500,000,000 it is treated as an absolute Unix epoch. Otherwise it is adjusted from the last time-sync clock. Earlier records are spaced 5 minutes apart backwards. The app stores only values between 20 and 600 mg/dL.

## Sensor and transmitter status

- **Sensor Connected State:** byte 0 non-zero means attached. The app resets session and warm-up state on detach and shows a 2-hour warm-up on attach when no active glucose exists.
- **Sensor Expiration:** u32 LE in bytes 0 to 3. The app treats values above 1,500,000,000 as an absolute epoch, values above the last transmitter timestamp as a delta from the transmitter clock, and smaller values as seconds remaining. It caps the result at 6 days.
- **Sensor Calibration Expiration:** u32 LE in bytes 0 to 3, interpreted with the same epoch/delta/seconds rules. The app only applies values between 0 and 24 hours.
- **Battery Level:** standard 0x2A19 percent. The app ignores an initial 0 percent until a non-zero value has been read.

## Caveats and open questions

- This page describes the wire format implemented by MMT7821-Client. The decompiled official Guardian Connect app contains the same UUIDs, opcode flow, crypto primitives and fixed key in all 10 checked versions. OpenMinimed has not verified this format on a transmitter.
- The official Guardian Connect app versions checked do not reference CGMS `0x181F`, CGM Measurement `0x2AA7`, SOCP `0x2AAC` or SAKE service `0xFE82`. A [public gist labelled Guardian Connect](https://gist.github.com/ViktorSchlaffer/75a1b6a6a9dff961da58fdaa6f40d8fa) shows those services. That dump likely came from a different transmitter generation or was mislabelled. Do not use it as evidence for the MMT-7821 protocol.
- The repository does not name the exact official Guardian Connect app version, APK build, or transmitter firmware version that it was developed against. Its protocol matches the earliest available EU version 3.2.0 and the latest available US version 4.3.0.
- The repository contains no packet captures and only two packet tests. `tests/test_packets.py` checks the CRC-16 test vector, the Ready/Data header offsets and CRC mismatch behavior. It does not test a complete pairing, time sync, calibration or backfill exchange.
- The app stores its random `AppKey`, glucose history and therapy entries in local app storage. It does not upload to CareLink.

## Sources

- [EvgeniyKrasnyanskiy/MMT7821-Client](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client), commit `50aec93` (tag `v1.17.2`)
- [README](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client/blob/50aec9317727c9f1632ec5be01437d31ee79b560/README.md)
- [GuardianBleService.java](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client/blob/50aec9317727c9f1632ec5be01437d31ee79b560/app/src/com/openmedtronic/guardian/GuardianBleService.java)
- [GuardianCrypto.java](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client/blob/50aec9317727c9f1632ec5be01437d31ee79b560/app/src/com/openmedtronic/guardian/GuardianCrypto.java)
- [tests/test_packets.py](https://github.com/EvgeniyKrasnyanskiy/MMT7821-Client/blob/50aec9317727c9f1632ec5be01437d31ee79b560/tests/test_packets.py)
- Official Guardian Connect APKs, EU 3.2.0 to 3.5.0 and US 4.1.0 to 4.3.0 (see [APK inventory](apk_inventory.md))
- [APKPure Guardian Connect versions](https://apkpure.com/guardian-connect/com.medtronic.diabetes.guardianconnect/versions)
- [ViktorSchlaffer Guardian Connect GATT dump](https://gist.github.com/ViktorSchlaffer/75a1b6a6a9dff961da58fdaa6f40d8fa), conflicting and unconfirmed for MMT-7821
- [Medtronic product compatibility chart](https://hcp.medtronic-diabetes.com.au/sites/default/files/compatibility_chart_780g.pdf)
- [Guardian Connect user guide with Enlite and Guardian Sensor 3 variants](https://resources.cloud.medtronic-diabetes.com/sites/prd/files/documents/2022-03/guardian-connect-aplicatie-32-lot-1.pdf)

See [Guardian Connect app](guardian-connect-app.md), [Guardian Connect transmitter](../transmitters/guardian-connect.md), [Guardian 3](../sensors/guardian-3.md), [Glossary](../../glossary.md).
