# SAKE protocol documentation

Medtronic uses a custom cryptographic protocol over the GATT layer. It has a handshake that derives a session key and exchanges permits. After the handshake, selected GATT traffic is sequenced, encrypted and authenticated with AES.

## Versions and usage

| Version | Handshake | Usage |
|---|---|---|
| SAKE v1 | Static key database, 6 message challenge and CMAC carousel, permit exchange, SeqCrypt | Normal 700-series pump links: MiniMed Mobile to 740G/770G/780G, pump to Bluetooth Guardian Link 3 (770G/780G) and Guardian 4 transmitters, Guardian app to Guardian 4 standalone transmitter, Accu-Chek Guide Link meter (device type 3) to pump, and CareLink Uploader/Windows uploader paths |
| SAKE v2 | Passkey plus SRP-6a, then permit exchange and the same secure link | Protocol version 2 path in MiniMed Mobile 2.5.0 code. `libandroid-sake-lib.so` v260 ships in MiniMed Mobile 2.6.0 and later builds, selected for interface version 2.0 and passkey pairing. Simplera standalone app uses SAKE v2 to pair with Simplera sensors. No production pump has been confirmed to use it yet. MiniMed Flex uses TLS 1.3, not SAKE v2 |

Older Paradigm 5xx/7xx, Veo and 530G pumps use sub-GHz radio protocols and do not use the 700-series BLE SAKE link. 630G, 640G and 670G pumps have no Bluetooth/BLE; they use 2.4 GHz IEEE 802.15.4 proprietary Medtronic RF (Tel-D in the FDA 770G SSED) for the Guardian Link 3 RF transmitter, Contour Next Link 2.4 meter and upload traffic. The 770G was the first MiniMed pump with BLE. Remaining 600-series meter/CGM key details are partly unverified.

Detailed pages:

- [SAKE v2](sake-v2.md)
- [SAKE permit verification](sake-permits.md)
- [SAKE key databases](key_databases.md)

## Architecture

SAKE has a server and a client part. The BLE peripheral is the server and the connecting central is the client. For a pump connection, the pump is the central and SAKE client, while the phone is the peripheral and SAKE server. See [App GATT services](../services/app-services.md) and [Bluetooth communication](bluetooth.md).

## Key databases

Key databases are static for each device type and model pair. See the format and published values in [SAKE key databases](key_databases.md).

## Advertising

Observed in MiniMed Mobile 2.5.0 (`ge.C6639x2.getAdvertisingData`). The app advertises as a peripheral with:

- One 16-bit service UUID: `0xFE82` when pairing and `0xFE81` when reconnecting an already paired pump.
- Manufacturer-specific data with company ID 505 (`0x01f9`, Medtronic): first payload byte is `0x00` when pairing and `0x80` when reconnecting, followed by the device identifier string. See [Bluetooth communication](bluetooth.md).
- TX power level.

Advertising uses low-latency mode and high TX power.

## Initialization

After BLE connection to a SAKE-compatible device:

1. The connecting client subscribes to the server SAKE characteristic for notifications.
2. The server sends 20 zero bytes as a notification.
3. The client writes 20 zero bytes to the characteristic.
4. Both devices start the handshake and exchange the messages below on the same characteristic.

If something fails during the handshake, the protocol sends random garbage instead of nothing. This is likely a security feature and lets the other side fail faster than waiting for a timeout.

The handshake is repeated after a BLE timeout of a few minutes or about every four hours. Older pump and transmitter links use legacy BLE pairing with Just Works, not LE Secure Connections.

## Handshake procedure

All handshake messages are 20 bytes. Random padding fills unused bytes. Message names use the overall order and the sender: `0_s` is the first message, sent by the server.

### 0_s - server announcement

| Byte | Meaning |
|---|---|
| 0 | Server device type |
| 1 | Constant `0x01`, likely protocol version |

### 1_c - client keys and type

| Byte | Meaning |
|---|---|
| 0-7 | Client key material |
| 8 | Client device type |
| 9-12 | Client nonce |

### 2_s - server key and authentication

| Byte | Meaning |
|---|---|
| 0-7 | Server authentication tag |
| 8-15 | Server key material |
| 16-19 | Server nonce |

Server authentication tag:

```
server_tag = CMAC_AES_8(
  key = DB.handshake_auth_key,
  msg = server_key_material + client_key_material + DB.derivation_key
)
```

`handshake_auth_key` and `derivation_key` come from the server pre-shared key database.

### 3_c - client authentication

| Byte | Meaning |
|---|---|
| 0-7 | Client authentication tag |

Client authentication tag:

```
client_tag = CMAC_AES_8(
  key = DB.handshake_auth_key,
  msg = server_tag + server_key_material + DB.derivation_key
)
```

The server recomputes the client tag and compares it with the received value.

### 4_s - server permit

After this point, traffic is sequenced and SAKE-encrypted. This message establishes a permit on the client side. Each key database has `permit_decrypt_key` and `permit_auth_key` for this.

The server takes the `handshake_payload` from the key set associated with the current remote device type, appends one random padding byte and SAKE-encrypts that:

```
cipher = SAKE_encrypt(
  msg = (DB.handshake_payload + (1 random byte))
)
```

The resulting 20 bytes of ciphertext are transmitted to the client. The client removes the padding byte after SAKE decryption and decrypts the 16-byte `handshake_payload` with `permit_decrypt_key` using AES in ECB mode. `permit_auth_key` verifies the AES-CMAC truncated to 4 bytes.

The decrypted permit plaintext layout:

| Byte | Meaning |
|---|---|
| 0 | Constant `0x00` |
| 1 | Server device type |
| 2 to 11 | 10 proprietary bytes |
| 12 to 15 | First 4 bytes of AES-CMAC over bytes 0 to 11 |

The client verifies the permit by recomputing its CMAC tag:

```
permit_tag = CMAC_AES_4(
  key = DB.permit_auth_key,
  msg = server_permit[0..11]
)
```

Verification succeeds when the recomputed tag matches `server_permit[12..15]`. The server does not create the permit itself. The permit is stored in the SAKE key database by the entity that distributes the key databases.

### 5_c - client permit

Same 16-byte permit plaintext layout, sent from client to server with the prover device type and the same random padding rule. The server decrypts with its own `permit_decrypt_key` and verifies the 4-byte CMAC with `permit_auth_key`.

## Session key derivation

After messages 2 and 3 succeed, both sides derive the session cipher key:

```
session_key = AES_ECB_encrypt(
  key = derivation_key,
  plaintext = server_key_material + client_key_material
)
```

The result is 16 bytes. Nonce material is `client_nonce + server_nonce`, 8 bytes total.

## SeqCrypt encrypted frames

Encrypted frame layout:

```
ciphertext + seq_byte + mac_first_two_bytes
```

The trailer is 3 bytes. `seq_byte` carries the sequence delta. The last two bytes are the first two bytes of a 4-byte CMAC tag.

Receiver verification:

1. Compute `d = (msg[-3] - (self.seq // 2)) & 0xFF`.
2. Compute `seq = self.seq + 2 * d`.
3. Build 5-byte big-endian `seq` followed by the 8-byte static nonce.
4. Left-pad the 13 bytes to 16 bytes with zeros for CMAC input.
5. Compute CMAC-AES with 4-byte tag over `nonce_padded + ciphertext`.
6. Combine the two received tag bytes with the last two computed tag bytes.
7. Verify the reconstructed 4-byte tag.
8. On success, set `self.seq = seq + 2` and decrypt ciphertext with AES-CTR using the 16-byte nonce.

Only two bytes of the 4-byte tag travel on the wire. The verifier reconstructs the remaining two bytes.

## Permit and payload semantics

After session keys are set, messages 4 and 5 carry a 16-byte `handshake_payload` plus one random padding byte before session encryption.

- If the decrypted 16-byte value matches a device `handshake_payload` from static keys, it is treated as a payload match.
- Otherwise, the receiver tries `permit_decrypt_key` with AES ECB on the 16-byte value.
- The decrypted permit is 16 bytes: 12 bytes permit data and 4 bytes CMAC with `permit_auth_key`.
- The code checks `plain[0] == 0` and `plain[1] == prover_device_type`.

## Passkey pairing and Secure Control Point

MiniMed Mobile 2.5.0 has passkey pairing (SAKE v2) and uses the pump's [Secure Control Point](../services/idd-service.md#secure-control-point) for an exchange after the v2 handshake. SAKE v1 reconnects do not use that characteristic. See [SAKE v2](sake-v2.md).

## Open questions

- Exact `x` derivation formula in SAKE v2 SRP-6a.
- Whether any production pump uses interface version 2.0 or SAKE v2.
- Whether SAKE keys survive pump software updates.

## Related private documentation

- [Secure Session Establishment](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/secure-session/secure-session-establishment.md)
- [Teneo](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/teneo/overview.md)
- [GATT stream protocol internals](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/gatt-stream/protocol.md)
