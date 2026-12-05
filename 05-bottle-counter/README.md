# 05 – Bottle counter on a packaging line

## Scenario
A conveyor belt carries bottles into a box at the end of a packaging line. Each box holds **10 bottles**. A photoelectric sensor counts the bottles; when the box is full, the belt stops until the operator changes the box.

## I/O table

| Symbol | Description | Type | Address |
|---|---|---|---|
| S0 | Stop push button | Input, NC | I0.0 (%IX0.0) |
| S1 | Start push button (also resets the jam alarm) | Input, NO | I0.1 (%IX0.1) |
| F1 | Overload relay auxiliary contact (95-96) | Input, NC | I0.2 (%IX0.2) |
| B1 | Photoelectric sensor (one pulse per bottle) | Input, NO | I0.3 (%IX0.3) |
| S3 | "Box changed" push button (reset) | Input, NO | I0.4 (%IX0.4) |
| S4 | "End of shift" push button | Input, NO | I0.5 (%IX0.5) |
| KM1 | Conveyor motor contactor | Output | Q0.0 (%QX0.0) |
| H1 | Pilot light "box full, change it" | Output | Q0.1 (%QX0.1) |
| H2 | Pilot light "overload" (steady) / "jam" (blinking) | Output | Q0.2 (%QX0.2) |
| H3 | Pilot light "box almost full" (8 bottles or more) | Output | Q0.3 (%QX0.3) |
| H4 | Pilot light "shift target reached" | Output | Q0.4 (%QX0.4) |
| Marcha | Line started by the operator (memory) | Internal | – |
| CTU_0 → nBotes | Bottles in the current box (CV, `WORD`), preset 10 | Internal | – |
| CTU_1 → nTurno | Bottles in the current shift (CV, `WORD`) | Internal | – |
| nObjetivoTurno | Shift target parameter: `WORD := 1500` | Internal | – |
| TON_0 → KA1 | Jam detection: B1 covered for more than 3 s (latched) | Internal | – |
| TON_1, TON_2 → KA2, KA3 | Blinking oscillator for H2 on jam (0.5 s / 0.5 s) | Internal | – |

## How it works
- **S1** starts the line, **S0** stops it. A tripped overload **F1** stops it and lights **H2** (steady).
- **B1** counts the bottles that fall into the box (CTU).
- After **10 bottles**, the belt stops by itself and **H1** lights up.
- The operator changes the box and presses **S3** → the counter goes back to 0, H1 switches off and the belt **restarts automatically**, but only if nobody pressed stop and the overload has not tripped.
- While H1 is on, S1 cannot start the belt.
- The bottle count (`nBotes`) can be seen at any time in online mode.

### Extension
- **Box almost full:** **H3** lights up from **8 bottles**, so the operator can prepare the next box.
- **Shift counter:** a second counter (`nTurno`) counts all the bottles of the shift. It is **not** reset by S3 (box change), only by **S4** at the end of the shift. When it reaches the shift target (`nObjetivoTurno`), **H4** lights up, but the belt **keeps running**: it is a goal reached, not a limit.
- **Jam detection:** if B1 stays covered for more than **3 s** while the belt is running, a bottle is stuck. The belt stops and **H2 blinks** (steady H2 = overload, blinking H2 = jam). When the jam is cleared, the belt does **not** restart by itself: the operator presses **S1** once to reset the alarm and restart.

## Design
- **Key idea: separate the operator's command from the motor.**
  - `Marcha` remembers that the operator started the line: `S1 → (S) Marcha`, `/S0 ∨ /F1 ∨ KA1 → (R) Marcha`.
  - `KM1` only says whether the belt moves **right now**: `Marcha · /CTU_0.Q → KM1`, with a **normal coil**.
  - When the box is full, KM1 stops but `Marcha` is still TRUE, so after S3 the belt restarts by itself. If S0 was pressed meanwhile, `Marcha` is FALSE and the belt stays stopped.
- **Box counter:** `CU = B1 · KM1` (bottles are only counted while the belt is moving, so a hand in front of the sensor with the belt stopped does not count), `RESET = S3`, `PV = 10`, `Q → H1`, `CV → nBotes`. The CTU counts rising edges only, so one bottle = one count.
- **Almost full:** a comparison block `GE` (greater or equal): `nBotes ≥ 8 → H3`. It reuses the box counter instead of adding a second counter that would have to stay in sync.
- **Shift counter:** `CU = B1 · KM1`, `RESET = S4`, `PV = nObjetivoTurno`, `Q → H4`, `CV → nTurno`. The target is a **parameter** (a variable), so it can be changed without editing the program.
- **Jam detection:** `B1 · KM1 → TON_0 (T#3S) → (S) KA1`. The timer only runs with the belt moving: if the belt stops with a bottle in front of the sensor (box full, stop), it is not a jam.
  - `KA1 → (R) Marcha`: the jam stops the line and a new start is required.
  - `S1 · /B1 → (R) KA1` is the **first network**, so one press of S1 resets the alarm and restarts the belt. The `/B1` means the alarm can only be reset once the jam has been cleared.
- **SET/RESET vs. normal coil:** SET/RESET is used for things the PLC has to *remember* (`Marcha`, the jam alarm). Outputs that can be described with the current conditions use a normal coil, so each output is written in only one network.
- No GRAFCET in this exercise: there is no sequence of steps, only a start/stop memory and counters running in parallel.

## Wiring
- **Power circuit:** Q1 → Q2 → KM1 → F1 → conveyor motor M1.
- **Control circuit:** protected by a circuit breaker (Q3) and an RCD (Q4). S0 and F1 (95-96) wired **NC** (fail-safe); S1, S3, S4 and B1 wired NO to the PLC inputs. Contactor coil and pilot lights between the PLC relay outputs and neutral.

## Files
- `05-bottle-counter.project` – CODESYS project

### Wiring diagram (power + PLC)
![Wiring diagram](diagram.png)

### Program
![Program part 1](screenshot-program-1.png)
![Program part 2](screenshot-program-2.png)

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

### Box almost full (8 bottles, H3 on)
![Almost full](screenshot-almost-full.png)

### Shift target reached (target temporarily set to 15 for testing, H4 on, belt still running)
![Shift target](screenshot-shift-target.png)

### Jam detected (B1 covered for more than 3 s, belt stopped, H2 blinking)
![Jam](screenshot-jam.png)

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
| 9 | F1 → FALSE at any moment | KM1 off, H2 steady | ✅ |
| 10 | F1 still FALSE, S1 pressed | Belt does not start | ✅ |
| 11 | 7 bottles / 8th bottle | H3 off / H3 on | ✅ |
| 12 | S3 after a full box | H1 and H3 off | ✅ |
| 13 | Box full → S3 | `nBotes` = 0, `nTurno` keeps counting | ✅ |
| 14 | `nTurno` reaches the target | H4 on, belt keeps running | ✅ |
| 15 | S4 pressed | `nTurno` = 0, H4 off, `nBotes` unchanged | ✅ |
| 16 | B1 kept TRUE for 3 s while running | Belt stops, H2 blinking | ✅ |
| 17 | Jam cleared (B1 FALSE) | Belt does **not** restart by itself | ✅ |
| 18 | S1 pressed once after clearing the jam | Alarm reset, belt restarts | ✅ |
| 19 | S1 pressed with B1 still covered | Alarm stays active | ✅ |
| 20 | Belt stopped with a bottle in front of B1 for more than 3 s | No jam alarm | ✅ |

## Versions
- v1 – basic version: start/stop memory, bottle counter (CTU) with automatic restart after the box change
- v2 – extension: "almost full" light with a comparison block (GE), shift counter with target parameter, jam detection with blinking alarm
