# OpenMinimed Documentation

Technical documentation for Medtronic MiniMed pumps, sensors, transmitters, apps and related protocols.

This repository is public. It contains reusable device and protocol facts.

## General

- [Glossary](glossary.md)
- [Roadmap and open questions](roadmap.md)
- [GATT data conventions](reference/gatt-data-conventions.md)
- [Ecosystem and related projects](ecosystem/related_projects.md)
- [Sources](sources.md)

## Devices

- [Device overview](device_overview.md)
- [Device page index](devices/README.md)
- [APK inventory](devices/apps/apk_inventory.md)

## Protocols

- [Bluetooth communication](protocols/bluetooth.md)
- [GATT Streaming](protocols/gatt-streaming.md)
- [SAKE protocol v1](protocols/sake.md)
- [SAKE v2](protocols/sake-v2.md)
- [SAKE permit verification](protocols/sake-permits.md)
- [SAKE key databases](protocols/key_databases.md)

## Services

- [Pump GATT services](services/pump-services.md)
  - [Continuous Glucose Monitoring Service](services/cgm-service.md)
  - [History And Trace Service](services/hat-service.md)
  - [Insulin Delivery Service](services/idd-service.md)
  - [Network Operational State Service](services/nos-service.md)
- [App GATT services](services/app-services.md)

## Hardware

- [Charger notes](hardware/charger_notes.md)
- [Sensors and transmitters](hardware/device_models.md)
- [Simplera board photos](hardware/simplera_board_photos/)

## Evidence and conventions

Use these evidence levels where a source or certainty matters: verified, decompiled, code-read, documented or inferred. See [GATT data conventions](reference/gatt-data-conventions.md) for byte order, field types and notational rules.
