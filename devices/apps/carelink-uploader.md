# CareLink Uploader (Windows)

Medtronic CareLink Uploader desktop application for Windows.

## Role

- Uploads pump data to CareLink through a Bluetooth adapter.
- Used when a phone upload is not available or not wanted.
- Separate from MiniMed Mobile and uses a different SAKE client identity.

## Components

- Java application with `libuploader.dll`
- WhiteCryption Secure Key Box and SAKE native interface
- GATT stream bridge
- Encrypted trace log

## Security research

Detailed analysis, open items and source references are in the private [Windows CareLink Uploader overview](https://github.com/OpenMinimed/DocumentationConfidential/blob/main/carelink-uploader/overview.md).

The Windows uploader uses its own SAKE client identity and key database, separate from the MiniMed Mobile pump key database.

## Open-source support

- 600SeriesAndroidUploader uses Contour Next Link 2.4, not CareLink Uploader.

See [Device overview](../../device_overview.md), [CareLink USB adapter](../accessories/carelink-usb.md), [Contour Next Link 2.4](../accessories/contour-next-link.md).
