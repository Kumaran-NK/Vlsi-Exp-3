# EXPERIMENT NO. 03
# Design and Implementation of 2:1 Multiplexer using Synopsys EDA Tools

---

## 1. Aim

To design and implement a 2:1 Multiplexer (MUX) using CMOS technology in Synopsys EDA tools and verify its functionality through transient simulation and waveform analysis.

## 2. Software and Tools Required

1. **Synopsys Custom Compiler** – To design the CMOS schematic.
2. **Synopsys PrimeWave Design Environment** – To configure simulation and analyse waveforms.
3. **Synopsys PrimeSim HSPICE / PrimeSim** – To perform circuit simulation.
4. **CMOS Process Design Kit (PDK)** – To provide NMOS and PMOS transistor models.
5. Computer with a compatible Linux operating system.

## 3. Theory

A multiplexer (MUX) is a combinational logic circuit that selects one input from multiple input signals and transfers the selected input to a single output line.

A 2:1 multiplexer consists of:

- Two data inputs (D0 and D1).
- One select input (S).
- One output (Y).

The select input determines which data input is transferred to the output.

**Working Principle:**

- When S = 0, input D0 is selected.
- When S = 1, input D1 is selected.

## 4. Boolean Expression

The Boolean expression of a 2:1 multiplexer is:

$$
\boxed{Y = \overline{S}D_0 + SD_1}
$$

**Where:**

- Y = Output
- S = Select input
- D0 = First data input
- D1 = Second data input
- S̅ = Complement of select input

## 5. Truth Table

| S | D0 | D1 | Output Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

**Observation:** When S = 0, output follows D0. When S = 1, output follows D1.

## 6. Logic Circuit Diagram

The 2:1 MUX can be implemented using three NAND gates and one NOT gate.

**Circuit Diagram:**

![2:1 MUX CMOS Circuit Diagram](ChatGPT%20Image%20Dec%2029%2C%202026%2C%2009_49_46%20AM.png)
![2:1 MUX CMOS Circuit Diagram](cmos_2to1_mux_schematic.svg)

**Logic implementation:**

1. Invert the select input S to obtain S̅.
2. AND D0 with S̅.
3. AND D1 with S.
4. OR the two intermediate outputs to obtain Y.

## 7. CMOS Transistor-Level Circuit

For a practical CMOS implementation, use the NAND-gate realization of the Boolean expression.

$$
Y = \overline{S}D_0 + SD_1
$$

**Using De Morgan's theorem:**

$$
N_1 = \overline{D_0\overline{S}}
$$

$$
N_2 = \overline{D_1S}
$$

$$
\boxed{Y = \overline{N_1N_2}}
$$

### Required Transistors

| Gate | NMOS | PMOS |
|---|---:|---:|
| Select inverter | 1 | 1 |
| NAND gate 1 | 2 | 2 |
| NAND gate 2 | 2 | 2 |
| NAND gate 3 | 2 | 2 |
| **Total** | **7** | **7** |

### Schematic Connection Diagram

Use the following connections when constructing your schematic in Synopsys Custom Compiler:

```text
                 ┌───────────┐
        S ───────┤   NOT     ├──── S'
                 └───────────┘

        D0 ─────────┐
                    ▼
                 ┌───────┐
        S' ──────┤ NAND 1├──── N1
                 └───────┘

        D1 ─────────┐
                    ▼
                 ┌───────┐
        S ────────┤ NAND 2├──── N2
                 └───────┘

        N1 ─────────┐
                    ▼
                 ┌───────┐
        N2 ───────┤ NAND 3├──── Y
                 └───────┘
```

**Important:** This is a gate-level schematic. Each NAND gate must be implemented using two PMOS and two NMOS transistors, and the inverter using one PMOS and one NMOS.

## 8. Circuit Design Procedure

### Step 1: Launch Synopsys Custom Compiler

1. Open Synopsys Custom Compiler.
2. Create a new library.
3. Associate the library with the available CMOS technology PDK.
4. Create a new cell named `MUX2_1`.
5. Select the schematic view.

### Step 2: Select Components

Choose the following components from the technology library:

- PMOS transistor
- NMOS transistor
- VDD supply
- GND supply
- Input voltage sources
- Output pin

### Step 3: Design the CMOS Circuit

1. Construct the select inverter using one PMOS and one NMOS.
2. Construct the first NAND gate using two PMOS and two NMOS transistors.
3. Construct the second NAND gate using two PMOS and two NMOS transistors.
4. Construct the third NAND gate using two PMOS and two NMOS transistors.
5. Connect the gates according to the Boolean expression.
6. Connect PMOS source and body terminals to VDD.
7. Connect NMOS source and body terminals to GND.
8. Connect the output terminal Y.

### Step 4: Connect Input Signals

Provide three input signals:

- D0 – First data input.
- D1 – Second data input.
- S – Select input.

Connect suitable DC and pulse voltage sources to the circuit.

### Step 5: Check the Schematic

1. Verify all transistor connections.
2. Check VDD and GND connections.
3. Verify input and output pins.
4. Run schematic check and correct any errors.

## 9. Simulation Procedure

1. Open Synopsys PrimeWave Design Environment.
2. Select PrimeSim HSPICE as the simulator.
3. Create a simulation testbench.
4. Configure the transient analysis.
5. Set the supply voltage according to the selected PDK.
6. Configure the input pulse sources.
7. Set rise time, fall time, pulse width and period.
8. Set the simulation stop time.
9. Select D0, D1, S and Y as waveform signals.
10. Run the simulation.
11. Observe and verify the output waveform.

## 10. Expected Waveform

The output waveform should follow the selected input.

| Select S | Selected Input | Expected Output |
|---|---|---|
| 0 | D0 | Y = D0 |
| 1 | D1 | Y = D1 |

**For example:**

- When S = 0 and D0 = 1, Y = 1.
- When S = 0 and D0 = 0, Y = 0.
- When S = 1 and D1 = 1, Y = 1.
- When S = 1 and D1 = 0, Y = 0.

The output should change according to the selected input after the circuit's propagation delay.

## 11. Expected Output and Result

The simulation should demonstrate the correct operation of the 2:1 multiplexer.

### Result

Thus, the 2:1 Multiplexer was successfully designed and implemented using CMOS technology in Synopsys EDA tools. The transient simulation results verified the correct operation of the circuit, where the output followed the selected input according to the select signal.

---
