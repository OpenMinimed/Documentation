# CareLink USB adapter

Medtronic CareLink USB adapter, also called Blue Adapter, ACC-190 in some user guides.

## Role

- BLE USB adapter used by the CareLink Uploader desktop app to read pump data.
- Used when phone upload is not used.
- Appears as a BLE link device to the uploader.
- Firmware update flow in MiniMed Mobile mentions pairing BLE adapter path; older pump guides also mention CareLink upload through Blue Adapter.

## Protocol and security

- Uploader talks to adapter over USB and to pump over BLE.
- Pump pairing and SAKE are handled by the Windows uploader through its own SAKE client key database, different from the MiniMed Mobile pump key database.
- Private analysis: [Windows CareLink Uploader overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink-uploader/overview.md).

## Open-source support

- No independent open adapter driver known to this documentation.

See [Device overview](../../device_overview.md), [CareLink Uploader](../apps/carelink-uploader.md).
