# Accu-Chek Guide Link

Roche Accu-Chek Guide Link blood glucose meter paired to Medtronic pumps.

## Role

- Sends BG readings to the pump over BLE.
- Reported with 740G, 770G and 780G in regions where sold. Medtronic's re-pairing guide also lists Accu-Chek meters for older pump generations; verify exact pump model support. Up to four meters can be paired on some pumps.
- Automated calibration or BG check depending on sensor generation.

## Hardware layout

![Accu-Chek Guide Link board front](images/accu-chek-guide-link-front.png)

_Accu-Chek Guide Link board front. Community image from the OpenMinimed Discord._

![Accu-Chek Guide Link board back](images/accu-chek-guide-link-back.png)

_Accu-Chek Guide Link board back with button contacts. Community image from the OpenMinimed Discord._

![Accu-Chek Guide Link UART trace detail](images/accu-chek-guide-link-uart.png)

_Board detail around U1 and UART test points. Community image from the OpenMinimed Discord._

Key components shown:

- U1: Analog Devices ADuCM350 (AD80/001Z-0) Cortex-M3 measurement and security controller.
- U2: CC2541 BLE radio.
- U3, U4: small support ICs.
- BT1 to BT3: battery contacts. Two MAXELL SR927W cells are used.
- BZ1: buzzer. J2: USB port. J3: strip connector. SW1 to SW4: button contacts on back.
- Y2 to Y4: crystals.

## Protocol and security

- BLE link, SAKE device type 3 for blood glucose meter.
- Pump pairs meter using firmware-side trust and SAKE keys.
- Hardware reports: ADuCM350 (AD80/001Z-0) and CC2541. One chip handles measurement, the other BLE.
- USB port is present on some units, though the device does not advertise USB functionality.

## Update and pairing warning

Medtronic update note says that in some countries the Accu-Chek Guide Link will no longer pair with a pump after a software update. BG readings can still be entered manually.

## Key notes

- Blood glucose meter pairing uses its own SAKE key database entry.
- One-sided key material: pump-side keys verify incoming meter permits. Overwriting pump keys can break a real meter's precomputed permit.
- Read-only pump key dump does not change pairing.

## Open-source support

No direct open driver known. Pump history records meter BG and calibrations after pairing.

See [Device overview](../../device_overview.md), [SAKE key databases](../../protocols/key_databases.md), [SAKE protocol](../../protocols/sake.md).
