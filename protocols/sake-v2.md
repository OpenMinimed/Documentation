# SAKE v2 (passkey and SRP-6a)

SAKE v2 is the protocol-version 2 handshake. It replaces the v1 static challenge and CMAC exchange with a passkey-based SRP-6a exchange, then runs the same permit exchange and encrypted session layer.

Sources: [PythonSake](https://github.com/OpenMinimed/PythonSake) `tools/sake_v260_emulate`, [SakeLibraryRE](https://github.com/OpenMinimed/SakeLibraryRE) sections 24 and 25, decompiled `libandroid-sake-lib.so` v260.

## Where SAKE v2 is used

- Selected by a nonzero protocol version field in `SAKE_CLIENT_S + 0x04` and `SAKE_SERVER_S + 0x04`. Observed value is `2`.
- The app binds the passkey with `Sake_Client_SetPasskey` or `Sake_Server_SetPasskey`.
- MiniMed Mobile 2.5.0 accepts interface version 2.0 and can run the SAKE 2.0 passkey path.
- `libandroid-sake-lib.so` v260 is shipped in MiniMed Mobile 2.6.0 and later builds.
- Simplera standalone app uses SAKE v2 to pair with Simplera sensors. Simplera app 1.5.2 contains `lib/armeabi-v7a/libandroid-sake-lib.so` with `Sake_Client_SetPasskey`, SRP state and protocol version fields. Flutter code strings include `SakeVersion.2`, `Handshake job for Sake 1 is skipped`, `pairToDeviceWithPasskey`, `SET_SAKE_PASSKEY` and `ENABLE_SAKE_SECURITY2`.
- Simplera Sync uses a per-sensor pairing code. Whether the pump side uses SAKE v2 for Simplera Sync is not yet verified. No production pump has been confirmed to use interface 2.0 or SAKE v2 in normal pairing.
- MiniMed Flex and the new MiniMed app use TLS 1.3 and certificates, not SAKE v2.
- PythonPumpConnector has an experimental `--sake-v2` path using the v260 library emulation. Normal 740G and 780G pairing uses SAKE v1.
- The pump [Secure Control Point](../services/idd-service.md#secure-control-point) exchange runs only after a v2 passkey handshake in MiniMed Mobile 2.5.0. SAKE v1 reconnects do not use it.

## Passkey

- `SAKE_PASSKEY_S` is 20 bytes: up to 16 bytes of passkey plus a length byte.
- `SakePasskey_FromInteger` packs a passkey as 4-byte big-endian.
- The native library rejects values above `999999` (`0x000f423f`). This enforces a 6-digit passkey independently of the app check.

## SRP-6a exchange

The SRP core runs in the real native library and has been validated end to end in emulation.

| Property | Value |
|---|---|
| Group | RFC 5054 1024-bit prime, `g = 2` |
| Hash | SHA-256 |
| Public values A and B on wire | 64 bytes each of the 128-byte group element |
| Salt | 16 bytes |
| Proofs M1 and M2 | 32 bytes each |
| Kick | 16 bytes |
| Success status | 1 byte `0x04` |
| Message length | `u32` little-endian at struct offset `+0x50` |

The private exponent `x` is not the textbook `H(salt || passkey)`. The real code uses two embedded constants, a 128-byte one and a 1-byte one, plus a 16-byte per-exchange value. The exact formula has not been reduced to a clean specification yet.

The session KDF is `SakeCrypto_DeriveSessionKey` (`0x166f8`). It uses `SakeCrypto_GenerateProof` and `SakeCrypto_DeriveKeyMaterialHF`, an HMAC-based PRF, with mode 6. The output feeds the AES-CTR and CMAC secure link.

## Handshake API and states

Native API:

- `Sake_Client_Handshake`
- `Sake_Server_Handshake`
- `Sake_Client_SecureForSending`
- `Sake_Client_UnsecureAfterReceiving`
- Server equivalents

On success, the secure link state is populated at `secureLink` (`+0x40`, 48 bytes) and marked established. The client side `SAKE_CLIENT_S` is 124 bytes, client memory is 952 bytes, server `SAKE_SERVER_S` is 172 bytes, and server memory is 948 bytes.

Errors:

- Passkey or SRP failure surfaces as SAKE handshake error `0x15`.
- SRP misuse surfaces as error `0x14`.
- Low-level SRP state and error codes collapse into the public SAKE error codes.

## Permit exchange

SAKE v2 still ends with the permit exchange.

The 80-byte per-peer key material layout used by the v260 code:

| Offset | Meaning |
|---|---|
| `0:32` | Unused by the permit path |
| `32:48` | This side's AES-ECB key for decrypting incoming permits |
| `48:64` | This side's AES-CMAC key for verifying incoming permits |
| `64:80` | This side's outgoing permit ciphertext, encrypted under the peer's decrypt key |

Permit plaintext layout:

| Byte | Meaning |
|---|---|
| 0 | `0x00` |
| 1 | Sender device type |
| 2 to 11 | 10 proprietary bytes |
| 12 to 15 | First 4 bytes of AES-CMAC over bytes 0 to 11 |

The receiver decrypts the 16-byte permit with AES-ECB using its own decrypt key and verifies the 4-byte CMAC with its own CMAC key. See [SAKE permit verification](sake-permits.md).

For real pump use, the existing v1 key database fields provide the three values needed: `permit_decrypt_key`, `permit_auth_key` and `handshake_payload`. `handshake_payload` is already the precomputed outgoing permit ciphertext. The sender forwards it unchanged, wrapped only by the session cipher. No separate pump secret is required for the permit step.

## Security model

SAKE v2 performs no certificate validation and has no public-key infrastructure. The native library has no RSA, ECDSA, ECC, X.509 or signature code. Its bignum code is used only for SRP modular arithmetic.

Peer authenticity is possession of the passkey plus the static permit key material. SRP-6a protects the passkey from offline dictionary attacks by an eavesdropper. If the passkey leaks or is shared widely, a party with the passkey is indistinguishable from a legitimate peer to this library.

## Open questions

- Exact `x` derivation formula in `SRP_HashToBignum`.
- Whether any production pump exposes interface 2.0 or uses SAKE v2.
- Complete protocol-v2 frame layout for every message.
- Behavior of v2 after pump software update.

## Related

- [SAKE protocol overview and v1](sake.md)
- [SAKE permit verification](sake-permits.md)
- [Secure Control Point](../services/idd-service.md#secure-control-point)
- [SAKE key databases](key_databases.md)
