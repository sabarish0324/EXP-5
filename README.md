# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |SABARISHWARAR| **Reg. No.:** | 26010660|
|---|---|---|---|
| **Date:** |5/12/26 | **Batch / Section:** | 26ODJ153|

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

<img width="1024" height="768" alt="WhatsApp Image 2026-12-06 at 11 16 11 PM" src="https://github.com/user-attachments/assets/a599f897-52ad-45eb-b905-ec06df675422" />



**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1024" height="768" alt="WhatsApp Image 2026-12-06 at 11 16 12 PM" src="https://github.com/user-attachments/assets/551e0166-5359-430c-ad6c-18e4d7a51210" />



**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation
<img width="1168" height="606" alt="WhatsApp Image 2026-12-04 at 5 53 25 PM" src="https://github.com/user-attachments/assets/69690267-193b-4184-b218-61967e971b45" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="1177" height="595" alt="image" src="https://github.com/user-attachments/assets/c1fc3430-0e81-4a82-8623-25c22914594c" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |12.0 |5.14 |
| 2 |13.0 |5.15 |
| 3 |14.0 |5.16 |
| 4 |15.0 |5.18 |
| 5 |16.0 |5.18 |
| 6 |17.0 |5.19 |


### B. Load regulation (Vin = ________ V, constant; VNL = ________ V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |5.14 |
| 2 |200 |5.20 |
| 3 |300 |5.20 |
| 4 |400 |5.20 |
| 5 |500 |5.21 |
| 6 |600 |5.21 |


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1024" height="768" alt="WhatsApp Image 2026-12-06 at 11 16 13 PM" src="https://github.com/user-attachments/assets/9b45f3ab-f710-49b1-8054-271a6d979aaa" />



**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1024" height="768" alt="WhatsApp Image 2026-12-06 at 11 16 13 PM 1" src="https://github.com/user-attachments/assets/ed54bf33-ce88-4795-8bf5-d87a5a535afa" />



**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
