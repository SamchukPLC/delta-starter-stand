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

## 2026-12-15 
- Refactored Modbus logic to a single `MODRW` instruction with dynamic operands:
  - `D2` = Slave ID (4)
  - `D3` = Function code (6 write / 3 read)
  - `D1` = Modbus register address
  - `D0` = Data to write
- Fixed `M1127` stuck-ON issue after PLC startup by using rising edges (`LDP M1127` / `LDP M1129`) and explicit reset of `M1122`.
- Verified start/stop and speed register write (register 77) work through the unified block.

## 2026-12-16 
- Added busy interlock `M20` to prevent overlapping Modbus transactions on half-duplex RS-485.
- Attempted readback of register 77 (Point Speed) with Function 03.
- **Key finding:** on DVP20EX2 COM2, `MODRW` stores received data in system buffer `D1296`, not in the S operand (`D0`). `D0` contained `4` (slave/status info) during read.
- Added `MOV D1296 D10` on transaction completion to store the actual read speed in `D10`.
- Result: write/readback chain works. Speed register 77 confirmed as R/W.

## 2026-12-18 
- Connected to Delta CP2000 (VFD370CP43B-21) via VFDSoft 1.58 over RS-485.
- Resolved "Checksum Error" by increasing communication timeout to 1000 ms.
- Backed up parameters from two spare drives (training/lab equipment).

## 2026-12-19 
- Studied DOPSoft (topics 87–97) and built HMI screen for DOP107BV.
- Configured USB CDC mode and uploaded HMI project.
- Added HMI elements: Start/Stop, Change speed, Read parameter, dynamic register number, speed setpoint, readback display.

## 2026-12-20 
- Assembled full stand and configured COM3 as Modbus RTU Slave for HMI:
  - `D1109 = 16#86` (9600 8N1), `M1136 = ON`, `D1255 = 1`, `D1252 = 100`.
- Replaced library `DFB_COM3_Protocol` (returned ErrCode=F) with manual COM3 initialization.
- Resolved bus conflict by disconnecting PC from COM3 during HMI testing.
- Verified full HMI ↔ PLC ↔ NT60 chain: Start, Stop, speed change, actual speed readback via `D1296 -> D10`.
