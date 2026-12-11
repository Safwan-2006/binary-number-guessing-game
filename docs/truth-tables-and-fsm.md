# Truth Tables & Finite State Machine (FSM) Specification

This document details the combinational logic, sequential attempt-counter transitions, output decoding, and Finite State Machine (FSM) model for the **4-Bit Digital Guess the Number** circuit.

---

## 1. System Signals & Pin Definitions

### Inputs
| Signal | Width | Label in Schematic | Description |
| :--- | :---: | :--- | :--- |
| `A[3:0]` | 4-bit | `Number in the circuit` (`A3`–`A0`) | Pre-configured 4-bit secret target number (0–15). |
| `B[3:0]` | 4-bit | `Enter Your Number Here` (`B3`–`B0`) | Player's 4-bit binary guess (0–15). |
| `Start` | 1-bit | `Press to start the game` | Active-high game enable (`1` = active, `0` = locked). |
| `Play` | 1-bit | `Press here to play` | Clock pulse input (`CLK`) used to submit/log an attempt. |
| `Reset` | 1-bit | `Reset` | Asynchronous active-high clear (`CLR`) for the attempt counter. |

### Outputs & Indicators
| Signal | Type | Label in Schematic | Description |
| :--- | :---: | :--- | :--- |
| `Try High` | LED | `Try High` | High when `A > B` and `Start = 1` (prompts player to guess higher). |
| `Try Low` | LED | `Try Low` | High when `A < B` and `Start = 1` (prompts player to guess lower). |
| `You Win` | LED | `You win` | High when `A = B` and `Start = 1`. |
| `You Lost` | LED | `You lost` | High when 3 attempts are exhausted (Q<sub>1</sub>Q<sub>0</sub> = `11`) without winning. |
| `Buzzer` | Audio | Buzzer (`OR` output) | Sounds upon game completion (`You Win` OR `You Lost`). |
| `Attempts` | 7-Seg | `Attempts` (via `7447`) | Displays the current attempt count (0 to 3) from Q<sub>1</sub>Q<sub>0</sub>. |

---

## 2. 4-Bit Magnitude Comparator Logic

### Bitwise Equality Intermediate Signals
Each bit pair (A<sub>i</sub>, B<sub>i</sub>) for `i ∈ {0, 1, 2, 3}` is compared using an **XNOR** gate (`'` denotes logical NOT, `·` denotes AND, `+` denotes OR, `^` denotes XOR):

```text
Xi = ~(Ai ^ Bi) = (Ai · Bi) + (Ai' · Bi')
```

### Magnitude Boolean Equations

* **Equal (`A = B`):**
  ```text
  (A = B) = X3 · X2 · X1 · X0
  ```

* **Secret Greater Than Guess (`A > B`):**
  ```text
  (A > B) = (A3 · B3') + (X3 · A2 · B2') + (X3 · X2 · A1 · B1') + (X3 · X2 · X1 · A0 · B0')
  ```

* **Secret Less Than Guess (`A < B`):**
  ```text
  (A < B) = (A3' · B3) + (X3 · A2' · B2) + (X3 · X2 · A1' · B1) + (X3 · X2 · X1 · A0' · B0)
  ```

### Comparator Truth Table
| Condition | X<sub>3</sub> | X<sub>2</sub> | X<sub>1</sub> | X<sub>0</sub> | Bit Comparison | A > B | A = B | A < B |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| A<sub>3</sub> > B<sub>3</sub> | 0 | × | × | × | A<sub>3</sub> = 1, B<sub>3</sub> = 0 | **1** | 0 | 0 |
| A<sub>3</sub> < B<sub>3</sub> | 0 | × | × | × | A<sub>3</sub> = 0, B<sub>3</sub> = 1 | 0 | 0 | **1** |
| A<sub>3</sub> = B<sub>3</sub>, A<sub>2</sub> > B<sub>2</sub> | 1 | 0 | × | × | A<sub>2</sub> = 1, B<sub>2</sub> = 0 | **1** | 0 | 0 |
| A<sub>3</sub> = B<sub>3</sub>, A<sub>2</sub> < B<sub>2</sub> | 1 | 0 | × | × | A<sub>2</sub> = 0, B<sub>2</sub> = 1 | 0 | 0 | **1** |
| A<sub>[3:2]</sub> = B<sub>[3:2]</sub>, A<sub>1</sub> > B<sub>1</sub> | 1 | 1 | 0 | × | A<sub>1</sub> = 1, B<sub>1</sub> = 0 | **1** | 0 | 0 |
| A<sub>[3:2]</sub> = B<sub>[3:2]</sub>, A<sub>1</sub> < B<sub>1</sub> | 1 | 1 | 0 | × | A<sub>1</sub> = 0, B<sub>1</sub> = 1 | 0 | 0 | **1** |
| A<sub>[3:1]</sub> = B<sub>[3:1]</sub>, A<sub>0</sub> > B<sub>0</sub> | 1 | 1 | 1 | 0 | A<sub>0</sub> = 1, B<sub>0</sub> = 0 | **1** | 0 | 0 |
| A<sub>[3:1]</sub> = B<sub>[3:1]</sub>, A<sub>0</sub> < B<sub>0</sub> | 1 | 1 | 1 | 0 | A<sub>0</sub> = 0, B<sub>0</sub> = 1 | 0 | 0 | **1** |
| A<sub>[3:0]</sub> = B<sub>[3:0]</sub> | 1 | 1 | 1 | 1 | All bits equal | 0 | **1** | 0 |

---

## 3. Sequential Attempt Counter (JK Flip-Flops)

The attempt tracker is implemented as a **2-bit asynchronous (ripple) up-counter** using two JK flip-flops (`FF0` for LSB Q<sub>0</sub>, `FF1` for MSB Q<sub>1</sub>):
* **Enable / Toggle Control:** J<sub>0</sub> = K<sub>0</sub> = J<sub>1</sub> = K<sub>1</sub> = `Start`.
* **Clocking:** `FF0` is clocked by `Play` (`Press here to play`); `FF1` is clocked by Q<sub>0</sub> (negative-edge ripple trigger).
* **Asynchronous Clear:** Both flip-flops share the active-high `Reset` line.

### JK Flip-Flop Excitation & Mode Table
| `Reset` | `Start` (`J = K`) | Clock Edge | Next State Q<sup>+</sup> | Operating Mode |
| :---: | :---: | :---: | :---: | :--- |
| `1` | × | × | `0` | Asynchronous Reset |
| `0` | `0` | ↓ | `Q` | Hold (Game Disabled) |
| `0` | `1` | ↓ | `Q'` | Toggle (Count Attempt) |

### Attempt Counter & 7447 BCD-to-7-Segment Table
The `7447` decoder receives `D = 0`, `C = 0`, `B = Q1`, `A = Q0` to drive the common-anode 7-segment display (`Attempts`).

| State (Q<sub>1</sub>Q<sub>0</sub>) | Next State (Q<sub>1</sub><sup>+</sup>Q<sub>0</sub><sup>+</sup>) on `Play` (`Start=1`) | 7447 Inputs (`DCBA`) | 7-Segment Display | Game Status |
| :---: | :---: | :---: | :---: | :--- |
| `00` | `01` | `0000` | **0** | Initial / Ready |
| `01` | `10` | `0001` | **1** | Attempt 1 logged |
| `10` | `11` | `0010` | **2** | Attempt 2 logged |
| `11` | `00` *(rolls over if clocked)* | `0011` | **3** | Max attempts reached (`You Lost` if `A ≠ B`) |

---

## 4. Output Decoding Logic & Master Truth Table

### Output Boolean Equations
```text
Try High = Start · (A > B)
Try Low  = Start · (A < B)
You Win  = Start · (A = B)
You Lost = Q1 · Q0 · (You Win)'
Buzzer   = You Win + You Lost
```

### Complete System Truth Table
| `Start` | Attempt Count (Q<sub>1</sub>Q<sub>0</sub>) | Comparator Condition | `Try High` | `Try Low` | `You Win` | `You Lost` | `Buzzer` |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| `0` | `00`–`10` | Any (×) | 0 | 0 | 0 | 0 | 0 |
| `0` | `11` | Any (×) | 0 | 0 | 0 | 1 | 1 |
| `1` | `00` (`0`) | A > B | **1** | 0 | 0 | 0 | 0 |
| `1` | `00` (`0`) | A < B | 0 | **1** | 0 | 0 | 0 |
| `1` | `00` (`0`) | A = B | 0 | 0 | **1** | 0 | **1** |
| `1` | `01` (`1`) | A > B | **1** | 0 | 0 | 0 | 0 |
| `1` | `01` (`1`) | A < B | 0 | **1** | 0 | 0 | 0 |
| `1` | `01` (`1`) | A = B | 0 | 0 | **1** | 0 | **1** |
| `1` | `10` (`2`) | A > B | **1** | 0 | 0 | 0 | 0 |
| `1` | `10` (`2`) | A < B | 0 | **1** | 0 | 0 | 0 |
| `1` | `10` (`2`) | A = B | 0 | 0 | **1** | 0 | **1** |
| `1` | `11` (`3`) | A > B | **1** | 0 | 0 | **1** | **1** |
| `1` | `11` (`3`) | A < B | 0 | **1** | 0 | **1** | **1** |
| `1` | `11` (`3`) | A = B | 0 | 0 | **1** | 0 | **1** |

> **Note:** On the 3rd attempt (Q<sub>1</sub>Q<sub>0</sub> = `11`), if the player matches the secret number (`A = B`), `You Win` asserts high (`1`), which passes through an inverter to block the 3-input `You Lost` AND gate (`0`).

---

