# 04 – Traffic light with pedestrian push button

## Scenario
A pedestrian crossing with one traffic light for cars and another one for pedestrians. First **sequence** exercise of the repository: the sequence was designed with a **GRAFCET** (IEC 60848) before programming it in LD.

## I/O table

| Symbol | Description | Type | Address |
|---|---|---|---|
| P1 | Pedestrian push button | Input, NO | I0.0 (%IX0.0) |
| S5 | Night mode selector (closed = night) | Input, NO (latching) | I0.1 (%IX0.1) |
| HV_C | Green light – cars | Output | Q0.0 (%QX0.0) |
| HA_C | Amber light – cars | Output | Q0.1 (%QX0.1) |
| HR_C | Red light – cars | Output | Q0.2 (%QX0.2) |
| HV_P | Green light – pedestrians | Output | Q0.3 (%QX0.3) |
| HR_P | Red light – pedestrians | Output | Q0.4 (%QX0.4) |
| H_ESP | "Wait" pilot light on the push button | Output | Q0.5 (%QX0.5) |
| X0 … X6 | GRAFCET steps | Internal | – |
| bInit | First-scan pulse (activates the initial step) | Internal | – |
| TON_0 … TON_5 | Step timers (10 s, 3 s, 1 s, 8 s, 4 s, 2 s) | Internal | – |
| TON_6, TON_7 → KA1, KA2 | Blinking oscillator for HV_P (0.5 s / 0.5 s) | Internal | – |
| N_mod | Night mode active (night or leaving night) | Internal | – |
| TON_8, TON_9 → KA3, KA4 | Blinking oscillator for the night amber (0.5 s / 0.5 s) | Internal | – |
| TON_10 → KA5 | 3 s steady amber when leaving night mode | Internal | – |

## How it works
- **Rest:** green for cars, red for pedestrians.
- A pedestrian presses **P1** → **H_ESP** lights up. Cars keep the green until it has been on for **at least 10 s**.
- Sequence: amber for cars **3 s** → red for cars → **1 s** all red (safety) → green for pedestrians **8 s** → green for pedestrians **blinking 4 s** → red for pedestrians → **2 s** all red (safety) → back to rest. H_ESP switches off when the pedestrian green comes on.
- Pressing P1 during the sequence has no effect.
- Green for cars and green for pedestrians are **never** on at the same time.

### Extension: night mode
- With the selector **S5 closed**, the traffic light switches to night mode: **amber for cars blinking**, pedestrian lights **off**, and **P1 has no effect**.
- When S5 is **opened**, the amber stays **steady for 3 s** and the traffic light returns to rest (green for cars).
- **Design decision:** night mode only starts from rest (X0). If S5 is closed during a pedestrian cycle, the cycle is always completed first, so nobody is left in the middle of the crossing while the lights change. As S5 is a selector (it stays closed), night mode starts automatically when the cycle returns to X0.

## GRAFCET

![GRAFCET](grafcet.png)

| Step | Active outputs | Transition to the next step |
|---|---|---|
| **0** (initial) | HV_C, HR_P | P1 |
| **1** | HV_C, HR_P, H_ESP | `10s/(X0+X1)` |
| **2** | HA_C, HR_P, H_ESP | `3s/X2` |
| **3** | HR_C, HR_P, H_ESP | `1s/X3` |
| **4** | HR_C, HV_P | `8s/X4` |
| **5** | HR_C, HV_P blinking | `4s/X5` |
| **6** | HR_C, HR_P | `2s/X6` → back to step 0 |

**The 10-second minimum green:** the timer of the transition 1 → 2 runs while step 0 **or** step 1 is active (`X0+X1`). It measures how long the cars have had the green, not how long ago P1 was pressed:
- If P1 is pressed 3 s after the green came on, step 1 waits the remaining 7 s.
- If P1 is pressed after 2 minutes of green, the amber comes on almost immediately.

## From GRAFCET to LD
- **One BOOL variable per step** (X0 … X6), activated with **SET** and deactivated with **RESET**.
- **Initial step:** `bInit : BOOL := TRUE;` → first network: `bInit → (S) X0` and `(R) bInit`. It only runs in the first PLC scan (first-scan pulse), because all BOOL variables start as FALSE and the sequence would never start without an active step.
- **Transitions = previous step · condition**, for example `X0 · P1 → (S) X1`. The step must always be part of the condition: without `X0`, P1 would act in the middle of the cycle and activate two steps at once.
- **Step timers:** one TON per timed transition, with the step as IN (`X2 → TON_1 (T#3S) → (S) X3`). The 10 s timer has X0 and X1 in parallel at IN, and its output goes in series with X1: `TON_0.Q · X1 → (S) X2`.
- **Each step resets the previous one** (`X1 → (R) X0`, `X2 → (R) X1` … `X0 → (R) X6`).
- **Outputs at the end**, with normal coils and the steps in parallel: `X0 ∨ X1 → HV_C`, `X0 ∨ X1 ∨ X2 ∨ X3 ∨ X6 → HR_P`, etc.
- **Blinking:** oscillator with two TON enabled by X5 (`X5 · /KA2 → TON_6 → KA1`, `KA1 → TON_7 → KA2`) and `HV_P = X4 ∨ (X5 · KA1)`: steady in step 4, blinking in step 5.
- **Debugging rule:** in online mode, exactly **one** X must be TRUE at any time in a linear GRAFCET like this one.

### Night mode in LD
- `S5 · X0 → (S) N_mod`: enter night mode, only from rest.
- `N_mod · /S5 → TON_10 (T#3S) → KA5` and `KA5 → (R) N_mod`: when S5 opens, 3 s of steady amber, then back to rest.
- So `N_mod` means "in night mode **or** leaving it", and `S5` tells which of the two.
- Night oscillator enabled by `N_mod · S5`.
- Amber for cars: `HA_C = X2 ∨ (N_mod · S5 · KA3) ∨ (N_mod · /S5)` → normal amber, blinking at night, steady when leaving.
- P1 blocked at night: `X0 · P1 · /N_mod → (S) X1`.
- All day lights (HV_C, HR_C, HV_P, HR_P, H_ESP) have `/N_mod` in series.
- Each network has a comment explaining its purpose.

## Wiring
- Control circuit protected by a circuit breaker (Q1) and an RCD (Q2).
- The six lamps are connected between the PLC relay outputs (Q0.0–Q0.5) and neutral.
- P1 (NO, 13-14) between +24 V DC and input I0.0.
- S5 (latching selector) between +24 V DC and input I0.1.
- Steps and timers are internal variables, so they do not appear in the wiring diagram.

## Files
- `04-traffic-light.project` – CODESYS project

### Wiring diagram
![Wiring diagram](diagram.png)

### Program
![Program part 1](screenshot-program-1.png)
![Program part 2](screenshot-program-2.png)
![Program part 3](screenshot-program-3.png)
![Program part 4](screenshot-program-4.png)
![Program part 5](screenshot-program-5.png)
![Program part 6](screenshot-program-6.png)

### Variables
![Variables part 1](screenshot-variables-1.png)
![Variables part 2](screenshot-variables-2.png)

### Rest (green for cars)
![Rest](screenshot-rest.png)

### Waiting (P1 pressed, H_ESP on)
![Waiting](screenshot-waiting.png)

### Green for pedestrians (step 4)
![Pedestrian green](screenshot-pedestrian-green.png)

### Green for pedestrians blinking (step 5)
![Pedestrian blink](screenshot-pedestrian-blink.png)

### Night mode (S5 closed, amber blinking)
![Night mode](screenshot-night.png)

### Leaving night mode (S5 open, 3 s steady amber)
![Night exit](screenshot-night-exit.png)

### S5 closed during a pedestrian cycle (night mode waits for rest)
![Night wait](screenshot-night-wait.png)

## Test table

| # | Action | Expected result | OK |
|---|---|---|---|
| 1 | PLC start | Step 0: HV_C + HR_P on | ✅ |
| 2 | No P1 pressed | Cars stay green indefinitely | ✅ |
| 3 | P1 pressed 3 s after the green came on | H_ESP on, amber starts when the green reaches 10 s | ✅ |
| 4 | P1 pressed after more than 10 s of green | H_ESP on, amber starts almost immediately | ✅ |
| 5 | Sequence running | Amber 3 s → all red 1 s → pedestrian green 8 s → blinking 4 s → all red 2 s → rest | ✅ |
| 6 | Pedestrian green starts | H_ESP off | ✅ |
| 7 | P1 pressed during the sequence | No effect | ✅ |
| 8 | Two cycles in a row | The second cycle starts normally with P1 | ✅ |
| 9 | Any moment | HV_C and HV_P never on together; only one step active | ✅ |
| 10 | S5 closed in rest | Amber blinking, all other lights off | ✅ |
| 11 | S5 kept closed for a long time | Night mode stays active | ✅ |
| 12 | P1 pressed in night mode | No effect (X1 stays FALSE) | ✅ |
| 13 | S5 opened | Amber steady 3 s, then green for cars (rest) | ✅ |
| 14 | S5 closed during a pedestrian cycle | Cycle finishes, then night mode starts | ✅ |
| 15 | Normal cycle after night mode | Works as in tests 3–8 | ✅ |

## Versions
- v1 – basic sequence designed with GRAFCET and programmed in LD (steps with SET/RESET)
- v2 – extension: night mode with S5 (blinking amber, 3 s steady amber when leaving, only entered from rest)
