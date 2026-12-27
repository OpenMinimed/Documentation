# Simplera app

Medtronic app for the standalone Simplera CGM sensor.

## Role

- Pairs with Simplera disposable sensor over BLE.
- Displays glucose and alerts.
- Uploads to CareLink.

## Platform

- Android package `com.medtronic.diabetes.simplera.eu`.
- Versions 1.3.x to 1.5.x seen in local archives.

## Protocol

- BLE link to all-in-one sensor.
- Uses SAKE v2 passkey and SRP-6a for pairing. APK 1.5.2 contains `libandroid-sake-lib.so` with passkey and SRP functions and Flutter strings `SakeVersion.2`, `pairToDeviceWithPasskey`, `SET_SAKE_PASSKEY` and `ENABLE_SAKE_SECURITY2`.
- Full GATT service and CGM record layout are not yet documented.
- Simplera Sync pump sensor is paired through the pump, not this app.

## Open-source support

- xDrip+ reads Simplera app notifications.
- CareLink followers read uploaded data.

## Related pages

Board photos are public in [Simplera board photos](../../hardware/simplera_board_photos/).

See [Device overview](../../device_overview.md), [Simplera](../sensors/simplera.md), [Simplera Sync](../sensors/simplera-sync.md).
