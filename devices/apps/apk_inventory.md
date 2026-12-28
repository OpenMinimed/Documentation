# APK inventory

Inventory of Medtronic Android app packages used for research. The binary files are not stored in this repository. Versions come from package filenames and analysis notes.

## Applications

| App | Package | Versions | Formats | Notes |
|---|---|---|---|---|
| MiniMed Mobile EU | `com.medtronic.diabetes.minimedmobile.eu` | 1.2.1, 1.3.1, 1.3.2, 2.1.0, 2.2.0, 2.2.1, 2.5.0, 2.6.0, 2.7.0, 2.8.0, 2.9.0 | APK, XAPK | 2.5.0 last readable Android build; 1.2.1 older analysis report exists for an older layout; 2.6.0+ protected. |
| MiniMed Mobile US | `com.medtronic.diabetes.minimedmobile.us` | 2.1.0, 2.2.0, 2.2.1, 2.5.0, 2.7.0, 2.8.0, 2.9.0, 3.1.0, 3.1.1, 3.1.2 | APK, XAPK | US variant |
| New MiniMed app | `com.minimed.diabetes.instinct.us` | 1.2.1 (Android), 1.3.1 build 208 (iOS) | XAPK with split APKs, IPA | MiniMed Flex pump app with Instinct, Simplera Sync and Guardian 4 support. Android 1.2.1 and iOS 1.3.1 studied. See [New MiniMed app](minimed-instinct.md). |
| Guardian | `com.medtronic.diabetes.guardian` | 1.1.0, 1.1.1, 1.3.0, 1.3.1, 1.3.2, 1.3.4, 1.4.0, 1.5.0, 1.5.1, 1.6.0 | APK, XAPK | 1.3.4 and 1.6.0 analyzed. See [Guardian app](guardian-app.md). |
| Guardian Connect EU | `com.medtronic.diabetes.guardianconnect` | 3.2.0, 3.3.0, 3.3.1, 3.4.0, 3.4.1, 3.4.3, 3.5.0 | APK | Older standalone Guardian Connect app. All versions analyzed for the private GATT protocol. See [Guardian Connect app](guardian-connect-app.md). |
| Guardian Connect US | `com.medtronic.diabetes.guardianconnect.us` | 4.1.0, 4.1.1, 4.3.0 | APK, XAPK | US variant. All versions analyzed for the private GATT protocol. |
| Guardian Clinical | `com.medtronic.diabetes.guardianclinical` | 1.1.0 | XAPK | Clinical variant |
| MiniMed Clinical | `com.medtronic.diabetes.minimedclinical` | 1.1.0, 2.0.0, 2.0.1 | APK | Clinical variant |
| Simplera EU | `com.medtronic.diabetes.simplera.eu` | 1.3.1, 1.3.2, 1.3.3, 1.5.0, 1.5.2 | XAPK | See [Simplera app](simplera-app.md). |
| FOTA updater EU | `com.medtronic.diabetes.fota` | 1.1.0, 1.2.0, 1.3.1, 1.3.4, 1.3.5 | APK, XAPK | Development key database found in this app family; see [SAKE key databases](../../protocols/key_databases.md). |
| FOTA updater US | `com.medtronic.diabetes.fota.us` | 1.3.4, 1.3.5 | XAPK | US variant |
| MiniMed Connect | unknown (MiniMed Connect Pump & CGM App) | 1.0.15 | APK | APKPure archive |

## Analysis copies

Duplicate analysis copies are kept outside this repository:

- `Guardian_134.apk` matches Guardian 1.3.4.
- `MiniMed_Mobile_220_original.apk` matches MiniMed Mobile EU 2.2.0.
- `mmm_250.apk` matches MiniMed Mobile EU 2.5.0.

## Notes

- Do not commit APK or XAPK files or extracted resources to this repository.
- Package signatures, Play Integrity, SafetyNet and server-side checks affect what can run on real hardware.
- Use only for research on devices and accounts you own or are authorised to test.
