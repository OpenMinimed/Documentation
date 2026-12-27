# Guardian 2 Link transmitter

Older Guardian transmitter generation for Enlite sensors, model MMT-7775.

## Variants

- Guardian 2 Link, MMT-7775.
- Works only with Enlite sensors.
- Used with 640G and some other Enlite-generation systems. Verify exact pump compatibility by region and firmware.
- Not the same transmitter as Guardian Link 3.

## Medtronic compatibility chart

Medtronic's 780G compatibility chart states:

- MiniMed 640G: Guardian 2 Link with Enlite Sensor, or Guardian Link 3 with Guardian Sensor 3.
- Guardian 2 Link works only with Enlite sensors.
- Guardian Link 3 works only with Guardian Sensor 3.
- Guardian Link 3 RF (630G/640G/670G) has `G` on front and Guardian Link 3 written underneath.
- Bluetooth Guardian Link 3 (770G/780G) has `GL3` on front and Guardian Link 3 written underneath.
- Guardian Connect (standalone) has `GC` on front and Guardian Connect written underneath.
- Guardian 2 Link has `G` on front and Guardian 2 Link written underneath; the label underneath identifies it.

Source: [Medtronic Diabetes product compatibility chart](https://hcp.medtronic-diabetes.com.au/sites/default/files/compatibility_chart_780g.pdf).

Public Enlite sources also list the Enlite sensor with Guardian 2 Link and MiniLink transmitters for Paradigm Veo. Medtronic's chart above does not list Veo. Verify by region and firmware.

## Radio and pairing

- 2.4 GHz radio generation.
- Pairs with Enlite sensor and compatible pump.
- Do not confuse with Guardian Link 3, which pairs only with Guardian Sensor 3.

## Difference from Guardian Link 3

- Guardian 2 Link: Enlite sensors only.
- Guardian Link 3: Guardian Sensor 3 only.
- Guardian Connect: standalone transmitter for Guardian Sensor 3.
- Guardian 4 transmitter: Guardian 4 sensor only, grey pump and orange standalone variants.

This explains community reports of two Guardian hardware generations. The sensor and transmitter generation must match.

## Open-source support

- Enlite sniffer and simulator projects by sarunia.
- CareLink followers read uploaded data.
- No direct open BLE driver from OpenMinimed for this transmitter.

See [Device overview](../../device_overview.md), [Enlite](../sensors/enlite.md), [Guardian Link 3](guardian-link-3.md), [600-series pumps](../pumps/530g-630g-640g-670g.md).
