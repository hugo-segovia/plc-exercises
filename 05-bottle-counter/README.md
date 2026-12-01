# 05 – Bottle counter on a packaging line

## Scenario
A conveyor belt carries bottles into a box at the end of a packaging line. Each box holds **10 bottles**. A photoelectric sensor counts the bottles; when the box is full, the belt stops until the operator changes the box.

## I/O table

| Symbol | Description | Type | Address |
|---|---|---|---|
| S0 | Stop push button | Input, NC | I0.0 (%IX0.0) |
| S1 | Start push button | Input, NO | I0.1 (%IX0.1) |
| F1 | Overload relay auxiliary contact (95-96) | Input, NC | I0.2 (%IX0.2) |
| B1 | Photoelectric sensor (one pulse per bottle) | Input, NO | I0.3 (%IX0.3) |
| S3 | "Box changed" push button (reset) | Input, NO | I0.4 (%IX0.4) |
| KM1 | Conveyor motor contactor | Output | Q0.0 (%QX0.0) |
| H1 | Pilot light "box full, change it" | Output | Q0.1 (%QX0.1) |
| H2 | Pilot light "overload tripped" | Output | Q0.2 (%QX0.2) |
| Marcha | Line started by the operator (memory) | Internal | – |
| CTU_0 → nBotes | Bottle counter (CV, `WORD`), preset 10 | Internal | – |

## How it works
- **S1** starts the line, **S0** stops it. A tripped overload **F1** stops it and lights **H2**.
- **B1** counts the bottles that fall into the box (CTU).
- After **10 bottles**, the belt stops by itself and **H1** lights up.
- The operator changes the box and presses **S3** → the counter goes back to 0, H1 switches off and the belt **restarts automatically**, but only if nobody pressed stop and the overload has not tripped.
- While H1 is on, S1 cannot start the belt.
- The bottle count (`nBotes`) can be seen at any time in online mode.

## Design
- **Key idea: separate the operator's command from the motor.**
  - `Marcha` remembers that the operator started the line: `S1 → (S) Marcha`, `/S0 ∨ /F1 → (R) Marcha`.
  - `KM1` only says whether the belt moves **right now**: `Marcha · /CTU_0.Q → KM1`, with a **normal coil**.
  - When the box is full, KM1 stops but `Marcha` is still TRUE, so after S3 the belt restarts by itself. If S0 was pressed meanwhile, `Marcha` is FALSE and the belt stays stopped.
- **Counter:** `CU = B1 · KM1` (bottles are only counted while the belt is moving, so a hand in front of the sensor with the belt stopped does not count), `RESET = S3`, `PV = 10`, `Q → H1`, `CV → nBotes`. The CTU counts rising edges only, so one bottle = one count.
- **SET/RESET vs. normal coil:** SET/RESET is used for things the PLC has to *remember* (`Marcha`, a push button that is released). Outputs that can be described with the current conditions ("the belt moves if the line is started and the box is not full") use a normal coil, so each output is written in only one network.
- No GRAFCET in this exercise: there is no sequence of steps, only a start/stop memory and a counter running in parallel.

## Wiring
- **Power circuit:** Q1 → Q2 → KM1 → F1 → conveyor motor M1.
- **Control circuit:** protected by a circuit breaker (Q3) and an RCD (Q4). S0 and F1 (95-96) wired **NC** (fail-safe); S1, S3 and B1 wired NO to the PLC inputs. Contactor coil and pilot lights between the PLC relay outputs and neutral.

## Files
- `05-bottle-counter.project` – CODESYS project

### Wiring diagram (power + PLC)
![Wiring diagram](diagram.png)

### Program
![Program](screenshot-program.png)

### Variables
![Variables](screenshot-variables.png)

### Belt running and counting
![Counting](screenshot-counting.png)

### Box full (belt stopped, H1 on)
![Box full](screenshot-box-full.png)

### After S3 (counter reset, belt restarted)
![Restart](screenshot-restart.png)

### Overload tripped (F1)
![F1](screenshot-f1.png)

## Test table

| # | Action | Expected result | OK |
|---|---|---|---|
| 1 | Start (S0, F1 = TRUE) | Everything off, `nBotes` = 0 | ✅ |
| 2 | S1 pressed | KM1 on | ✅ |
| 3 | B1 pulses while running | `nBotes` increases by 1 per bottle | ✅ |
| 4 | 10th bottle | KM1 off, H1 on | ✅ |
| 5 | S1 pressed with the box full | Belt does not move | ✅ |
| 6 | S3 pressed | `nBotes` = 0, H1 off, belt restarts by itself | ✅ |
| 7 | Box full → S0 → S3 | Counter reset, belt does **not** restart | ✅ |
| 8 | B1 pulses with the belt stopped | Not counted | ✅ |
| 9 | F1 → FALSE at any moment | KM1 off, H2 on | ✅ |
| 10 | F1 still FALSE, S1 pressed | Belt does not start | ✅ |

## Versions
- v1 – basic version: start/stop memory, bottle counter (CTU) with automatic restart after the box change
- Pending: extension (H3 "box almost full" from 8 bottles, shift counter reset with S4, jam detection on B1)
