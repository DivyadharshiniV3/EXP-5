# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Divyadharshini V| **Reg. No.:** |26004428 |
|---|---|---|---|
| **Date:** |04.12.2026| **Batch / Section:** |305-26ODJ153|

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
*[ Insert the line regulation circuit diagram here ]*
<img width="1012" height="526" alt="WhatsApp Image 2026-12-04 at 12 27 40 PM" src="https://github.com/user-attachments/assets/b19828c8-6b7b-4e8d-a214-0de0dc1addd8" />

**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation
*[ Insert the load regulation circuit diagram here ]*
<img width="1012" height="470" alt="WhatsApp Image 2026-12-04 at 12 28 13 PM" src="https://github.com/user-attachments/assets/30b57f9f-07ef-4877-bb34-f026ef7033b2" />

**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
*[ Paste the Proteus line regulation simulation screenshot here ]*
<img width="972" height="576" alt="WhatsApp Image 2026-12-04 at 12 28 38 PM" src="https://github.com/user-attachments/assets/81f053a9-fd3d-48b0-99af-d840da3bce6e" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
*[ Paste the Proteus load regulation simulation screenshot here ]*
<img width="950" height="566" alt="WhatsApp Image 2026-12-04 at 12 29 01 PM" src="https://github.com/user-attachments/assets/3b68ba67-9f68-4509-a836-1fbecb4d6913" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation
<img width="1280" height="970" alt="image" src="https://github.com/user-attachments/assets/25eec950-6107-41fd-99d4-0578462a3061" />

### B. Load regulation
<img width="1280" height="814" alt="image" src="https://github.com/user-attachments/assets/fb75259d-2e14-4c09-b4a2-6ac03af16606" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)
*[ Paste / draw the line regulation graph here ]*
<img width="1280" height="1097" alt="image" src="https://github.com/user-attachments/assets/c2f1cc13-ebca-4dbf-a75b-3494fd3b2f36" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)
*[ Paste / draw the load regulation graph here ]*
<img width="1280" height="1021" alt="image" src="https://github.com/user-attachments/assets/d0294b2e-ad8c-4963-8a9c-1d7cac11c31f" />

**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
