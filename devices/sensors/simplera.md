# Simplera

Simplera is an all-in-one disposable CGM sensor with no separate reusable transmitter. It is used standalone with the Simplera app.

## Variants

- Simplera standalone, MMT-5100 series reported. Verify exact regional model number.
- Simplera Sync is the pump version. See [Simplera Sync](simplera-sync.md).
- Standalone app package: `com.medtronic.diabetes.simplera.eu`.
- Board photos are in `hardware/simplera_board_photos/`.

## Hardware

![Simplera sensor PCB](images/simplera-front.jpg)

_Simplera sensor PCB, unit 1. Photo from OpenMinimed Documentation._

![Simplera sensor PCB second view](images/simplera-front-2.jpg)

_Simplera sensor PCB, unit 2. Photo from OpenMinimed Documentation._

![Simplera board chip marking location](../../hardware/simplera_board_photos/unit_1/chip-marking.png)

_Simplera board close-up with the arrow pointing to a chip marking location. The package appears unmarked or dot-marked; community assessment suggests a custom ASIC or flip-chip package (inferred). Photo from the OpenMinimed Discord._

- One-piece disposable sensor and electronics.
- Community PCB inspection found custom ASIC and a small MCU without useful markings.
- FCC filing OH2BLEGST1 references Simplera and MMT-5100.
- Sensor contains a BLE radio.
- More board photos: [Simplera board photos](../../hardware/simplera_board_photos/).

## Protocol and app

- Simplera app on Android package `com.medtronic.diabetes.simplera.eu`.
- Uses SAKE v2 with passkey and SRP-6a for sensor pairing. Simplera app 1.5.2 contains `libandroid-sake-lib.so` with passkey and SRP support. Flutter strings include `SakeVersion.2`, `Handshake job for Sake 1 is skipped` and `pairToDeviceWithPasskey`.
- Passkey is stored in the app keychain.
- BLE GATT service and CGM data layout are not yet documented.
- CareLink upload via Simplera app; CareLink treats device names containing `Simplera` as pump-family or CGM-family depending on endpoint.

## Open-source support

- xDrip+ reads Simplera app notifications via UI-based collector.
- CareLink followers read Simplera data from CareLink.
- No direct OpenMinimed BLE driver yet.

## Open questions

- BLE service and characteristic layout.
- Full SAKE v2 passkey and SRP exchange details on the sensor link.
- Sensor key storage.
- Difference between standalone and Sync firmware.
- CareLink payload fields for Simplera and Simplera Sync.

## Related pages

Board photos are in [Simplera board photos](../../hardware/simplera_board_photos/). See [Simplera app](../apps/simplera-app.md) and [Simplera Sync](simplera-sync.md).

See [Device overview](../../device_overview.md), [Simplera Sync](simplera-sync.md), [Simplera app](../apps/simplera-app.md).
