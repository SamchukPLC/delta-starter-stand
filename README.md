# delta-starter-stand
Personal training stand for Delta DVP20EX2, NT60 stepper, DOP107BV HMI. Modbus RTU, analog I/O, encoder.
# Delta Starter Stand

## Goal
Personal training stand to master Delta PLC programming, Modbus RTU, HMI integration, and analog I/O. 

## Hardware
- Delta DVP20EX2 (PLC)
- NT60 stepper driver + stepper motor
- Delta DOP107BV (HMI)
- Incremental encoder (24V)
- Signal generator (0-10V / 4-20mA)

## Current Status
- [x] PC ↔ NT60 communication verified (via USB-RS485)
- [x] Modbus RTU frame captured (Slave ID: 4, 115200 8N1)
- [x] DVP20EX2 programmed as Modbus RTU Master on COM2
- [x] Stepper motor runs/stops from PLC via MODRW
- [x] Speed control via Modbus register 77
- [x] Readback via MODRW (received data in system register D1296)
- [x] Unified MODRW with dynamic operands (D0–D3) and busy interlock M20
- [ ] HMI screen for manual control (DOP107BV)
- [ ] Analog input scaling (4-20mA / 0-10V)
- [ ] Encoder → RPM display

## Documentation
- `docs/notes.md` — engineering log
- `plc/` — ISPSoft program, screenshots, project file
