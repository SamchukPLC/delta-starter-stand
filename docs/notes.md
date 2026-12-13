Engineering Log

## 2026-12-13
- Verified NT60 hardware and wiring.
- Connected via USB-RS485 using NTConfigurator.
- Captured Modbus commands for Jog operation.
- **Parameters:** Slave ID = 4.
- **Findings:** Holding "Forward" in software sends `00 03` to register `0x12`. Releasing sends `00 06`.
