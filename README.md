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
- [x] Modbus RTU frame captured (Slave ID: 4, 9600 8E1)
  - Run Forward: `04 06 00 12 00 03 69 9B`
  - Stop: `04 06 00 12 00 06 A9 98`
- [x] DVP20EX2 programmed as Modbus RTU Master on COM2
- [x] Stepper motor runs/stops from PLC via MODRW
- [ ] HMI screen for manual control
- [ ] Speed control via Modbus register
- [ ] Analog input scaling
- [ ] Encoder RPM display

## Documentation
- `docs/notes.md` — engineering log
- `plc/` — ISPSoft program, screenshots, project file
