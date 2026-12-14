#Engineering Log

## 2026-12-13
- Verified NT60 hardware and wiring.
- Connected via USB-RS485 using NTConfigurator.
- Captured Modbus commands for Jog operation.
- **Parameters:** Slave ID = 4.
- **Findings:** Holding "Forward" in software sends `00 03` to register `0x12`. Releasing sends `00 06`.
- 
## 2026-12-14
- Configured DVP20EX2 COM2 as Modbus RTU Master:
  - `D1120 = 16#00C1` (115200 8N1)
  - `M1143 = ON` (RTU mode)
  - `M1120 = ON` (apply settings)
  - `D1129 = 100` (timeout, ms)
- Sent commands via `MODRW`: Slave 4, Function 6, Register `16#0012`, Data `D0`,`D1` (3 = start, 6 = stop), Length 1.
- **Key finding:** `M1122` must be set to trigger transmission; reset `M1122` on `M1127` (done) or `M1129` (timeout) for reliable handshake.
- Result: stepper motor runs and stops correctly from PLC.
