# Roadmap and open questions

## Documentation

- [X] Add device overview and per-device pages for pumps, sensors, transmitters, apps and accessories
- [X] Add ecosystem and related projects page
- [X] Add sources page and image credits
- [X] Expand glossary and cross-links
- [ ] Run final link check and secret scan before release

## Bluetooth and GATT

### CGM

- [X] Current sensor glucose
- [ ] Calibration status
- [X] Session start and session ID
- [X] Sensor remaining life time
- [X] Trend info
- [X] Time in range

### Device info

- [X] Pump name
- [X] Battery percentage
- [X] Version info
- [X] Model number
- [X] Display glucose unit

### Pump status

- [ ] Current date and time
- [X] SmartGuard state
- [X] Active insulin on board
- [X] Reservoir remaining amount
- [ ] Expected reservoir wear-out time
- [X] Active basal rate when not in SmartGuard

### History

- [X] Food intake
- [X] Insulin intake
- [X] Calibration and BG events
- [ ] Suspend and resume events
- [ ] Sport activity events

### Annunciations

- [ ] CGM low, high, before low and before high alerts
- [ ] IDD annunciations
- [ ] Research commands to clear alarms and warnings

MiniMed Mobile 2.5.0 never sends the standard _Snooze Annunciation_ (`0x0f69`) or _Confirm Annunciation_ (`0x0f99`) commands. Every write to the _Command Control Point_ after SAKE alone is rejected with ATT `0x08 Insufficient Authorization`. A next step is to test the [Secure Control Point](services/idd-service.md#secure-control-point) exchange.

## SAKE and security

- [ ] Document exact `x` derivation formula in SAKE v2 SRP-6a
- [ ] Verify whether any production pump uses interface version 2.0 or SAKE v2
- [ ] Verify whether SAKE keys survive pump software updates
- [ ] Document pump-to-CGM key database status and plan for obtaining it
- [ ] Document GATT stream library internals and wire layout

## Devices

- [X] Paradigm and Veo families
- [X] 530G, 630G, 640G, 670G
- [X] 720G, 740G, 770G, 780G
- [X] Flex and Fit
- [X] Enlite, Guardian 3, Guardian 4, Simplera, Simplera Sync, Instinct
- [X] MiniMed Mobile, Guardian app, Guardian Connect, Simplera app, new MiniMed app
- [X] Contour Next Link, Accu-Chek Guide Link, CareLink USB, Med-Link, RileyLink-class bridges

## Private research

Detailed FOTA, secure session, Flex, CareLink Uploader and hardware attack research is tracked in private OpenMinimed research notes.
