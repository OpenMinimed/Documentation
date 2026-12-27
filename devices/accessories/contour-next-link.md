# Contour Next Link 2.4

Ascensia/Roche Contour Next Link 2.4 blood glucose meter, wireless remote bolus remote and USB radio bridge for Medtronic 600-series pumps.

## Role

- Acts as blood glucose meter and wireless RF bridge to Medtronic 630G, 640G and 670G pumps.
- Sends BG readings and remote boluses to the pump.
- Plugs into USB on a PC or single-board computer for CareLink upload and third-party 600-series readers.
- 670G has no cloud or Bluetooth connection in this path. The PC or gateway uploads data.

## Remote bolus

- Sends a Normal/Manual Bolus or any Preset Bolus configured on the pump.
- Remote Bolus must be enabled on the pump at **Menu/Options > Utilities > Remote Bolus**. It is on by default.
- On 670G Remote Bolus is unavailable in SmartGuard Auto Mode, even if the setting is on.
- Up to six compatible meters can be connected. On 670G only one meter communicates with the pump at a time.
- On the meter select **Bolus**, choose **Manual Bolus** or **Preset Bolus**, confirm the amount and send. The pump and meter show confirmation, and the pump displays delivery.
- If Block Mode is enabled on the pump, the pump asks whether to proceed.
- Meter and pump must be within 6 feet (1.8 m).

## Protocol

- Radio: Zigbee IEEE 802.15.4 at 2.4 GHz, O-QPSK modulation, max 1 mW. Not Bluetooth/BLE.
- 600-series pumps (630G/640G/670G) have no BLE/Bluetooth radio; the Contour Next Link 2.4 is their meter link.
- USB HID interface carries pump and meter communication.
- `pazaan/decoding-contour-next-link` documents packet structure and history decoding.
- `szpaku80/reverse-engineering-contour-next-link-24` identified the TI CC2430 Zigbee radio and 802.15.4 layers.
- Tidepool uploader has Medtronic 600-series packet structure notes.
- `ondrej1024/ddguard` reads 640G/670G through this meter on a Raspberry Pi or similar.
- `pazaan/600SeriesAndroidUploader` archived 2022.

## Open issues

- USB-only bridge, no direct BLE pump link.
- Legacy tooling in Python 2 era, needs maintenance.
- 600-series packet details and firmware update path not fully documented.

## Sources

- [Contour Next Link 2.4 user guide](https://www.minimed.com/content/dam/documents/en-us/CONTOUR-Next-LINK-2.4-Meter-UserGuide.pdf)
- [MiniMed 630G remote bolus support page](https://www.minimed.com/en-us/support/product-support/630g/remote-bolus-settings)
- [MiniMed 630G remote bolus instructions](https://www.minimed.com/en-us/support/product-support/630g/remote-bolus)
- [MiniMed 640G system user guide](https://resources.cloud.medtronic-diabetes.com/sites/prd/files/documents/2022-03/minimed-640g-system_user_guide-mmol-englisch.pdf)
- [MiniMed 670G system user guide](https://www.minimed.com/content/dam/documents/en-us/MiniMed-670G-System-User-Guide.pdf)

See [Device overview](../../device_overview.md), [600-series pumps](../pumps/530g-630g-640g-670g.md), [CareLink Uploader](../apps/carelink-uploader.md).
