# Glossary

| Term | Definition |
|---|---|
| AHCL | Advanced Hybrid Closed Loop |
| BG | Blood Glucose |
| BLE | Bluetooth Low Energy |
| CGM | Continuous Glucose Monitoring |
| CGMS | Bluetooth SIG Continuous Glucose Monitoring Service (`0x181F`) |
| CM | Certificate Management service |
| E2E-CRC | End-to-end CRC, CRC-16/CCITT-FALSE (polynomial 0x1021, initial value 0xFFFF) appended to protected characteristic values |
| FLOAT | IEEE-11073 32-bit float |
| FOTA | Firmware over the air, used here for pump software updates |
| GAP | Generic Access Profile |
| GATT | Generic Attribute Profile |
| GATT stream | Windowed, acknowledged, CRC-checked transfer over a Medtronic data characteristic |
| GATT stream index | One-byte chunk index at the start of a GATT stream chunk |
| GATT stream request | Write of `0x80 + chunk index` to request the next chunk |
| GST | Glucose Sensor Transmitter |
| HAT / HATS | History And Trace Service, Medtronic bulk repository transfer |
| IDD | Insulin Delivery Device |
| IDP | Bluetooth SIG Insulin Delivery Profile |
| IDS | Bluetooth SIG Insulin Delivery Service (`0x183A`) |
| ISIG | Interstitial Signal, raw glucose sensor reading |
| LGS | Low Glucose Suspend |
| MMM | MiniMed Mobile app |
| MTS | Medtronic transfer service message layer used by the new MiniMed app |
| Channel3 | Application message protocol used by the new MiniMed app for Flex pump communication |
| NGP | Next Generation Pump, Medtronic 6xx and 7xx platform |
| NOS | Network Operational State service |
| Permit | 16-byte SAKE proof exchanged during handshake |
| PLGM | Predictive Low Glucose Management |
| PnP ID | Plug and Play ID characteristic (`0x2A50`) |
| RACP | Record Access Control Point (`0x2A52`) |
| SAKE | Medtronic authenticated key exchange and encrypted channel protocol |
| SeqCrypt | SAKE per-message encryption with sequence and CMAC trailer |
| SG | Sensor Glucose, measured in interstitial fluid |
| SOCP | CGM Specific Ops Control Point (`0x2AAC`) |
| SSE | Secure Session Establishment service |
| TBR | Temporary Basal Rate |
| Teneo | Medtronic device cloud for pump certificates, secure sessions and software updates |
| TLS | Transport Layer Security |
| TIR | Time in Range |
| SFLOAT | IEEE-11073 16-bit float |
