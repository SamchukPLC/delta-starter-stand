# delta-starter-stand
Personal training stand for Delta DVP20EX2, NT60 stepper, DOP107BV HMI. Modbus RTU, analog I/O, encoder.
# Delta Starter Stand

## Goal
Personal training stand to master Delta PLC programming, Modbus RTU, HMI integration, and analog I/O. Preparation for a US-based Controls Engineer role.

## Hardware
- Delta DVP20EX2 (PLC)
- NT60 stepper driver + stepper motor
- Delta DOP107BV (HMI)
- Incremental encoder (24V)
- Signal generator (0-10V / 4-20mA)

## Current Status
- [x] PC ↔ NT60 communication verified (via USB-RS485)
- [x] Modbus RTU frame captured (Slave ID: 4, Baud: 9600 8N1)
  - Run Forward: `04 06 00 12 00 03 69 9B`
  - Stop: `04 06 00 12 00 06 A9 98`
- [ ] Replicate frame from DVP20EX2 via ISPSoft
- [ ] HMI screen for manual control
- [ ] Analog input scaling
- [ ] Encoder RPM display

## Documentation
See the `docs/` folder for detailed notes and register maps.
