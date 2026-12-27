# SAKE permit verification

Permit verification is shared by SAKE v1 and v2.

## Algorithm

The tag is AES-128-CMAC from NIST SP 800-38B, truncated to 4 bytes.

For a received 16-byte permit blob:

1. Decrypt with AES-128-ECB using receiver `permit_decrypt_key`.
2. Check plaintext layout:
   - byte 0: `0x00`
   - byte 1: sender device type
   - bytes 2 to 11: 10 proprietary bytes
   - bytes 12 to 15: 4-byte tag
3. Compute:

```
tag = AES_CMAC(key = permit_auth_key, msg = plaintext[0:12])[0:4]
```

4. Verify `tag == plaintext[12:16]`.
5. Verify `plaintext[0] == 0` and `plaintext[1] == expected sender device type`.

In v2.60 native code this lives in `SakeClient_DecryptValidateServerPermitHF` and `SakeCrypto_VerifyMessageHF`. A decompiler treated the final check as zero. Disassembly confirmed a 4-byte truncated CMAC comparison.

## Related CMAC uses

- Handshake messages `2_s` and `3_c`: AES-CMAC truncated to 8 bytes.
- SeqCrypt message trailer: 4-byte CMAC, only first 2 bytes sent on wire.
- Permit: 4-byte CMAC inside the AES-ECB plaintext.

## v1 key database entry

| Field | Size |
|---|---|
| `derivation_key` | 16 bytes |
| `handshake_auth_key` | 16 bytes |
| `permit_decrypt_key` | 16 bytes |
| `permit_auth_key` | 16 bytes |
| `handshake_payload` | 16 bytes |

## v2 key material layout

| Offset | Meaning |
|---|---|
| `0:32` | Unused by the permit path |
| `32:48` | This side's AES-ECB key for incoming permits |
| `48:64` | This side's CMAC key for incoming permits |
| `64:80` | This side's outgoing permit ciphertext encrypted under peer decrypt key |

The v1 `handshake_payload` field is the precomputed outgoing permit ciphertext and can be passed directly to the v2 permit path.

## Directionality

Each side's key database entry is directional for a device-type pair.

- The pump entry for a meter has pump-side verifier keys for incoming meter permits and the pump's precomputed outgoing permit.
- It does not expose the meter-side verifier keys for incoming pump permits.
- An outgoing permit ciphertext can be replayed unchanged because it is precomputed under the peer's decrypt key.
- Overwriting pump keys makes a real peer's precomputed permit fail AES-CMAC verification under the changed pump key.

## Security properties

- The permit tag is truncated to 32 bits. This is weaker than full 128-bit CMAC, but keys remain 128-bit.
- Permit verification is symmetric. It is not a signature and has no public-key trust anchor.
- A party that knows both receiver keys (`permit_decrypt_key` and `permit_auth_key`) can construct a valid permit. Knowing only one key is not enough.
- SAKE v2 still requires the passkey and SRP proof in addition to the permit.

## Related

- [SAKE protocol v1](sake.md)
- [SAKE v2](sake-v2.md)
- [SAKE key databases](key_databases.md)
