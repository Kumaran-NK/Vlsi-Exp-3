# 2:1 Multiplexer – Design and Implementation Using Synopsys EDA Tools

\<p align="center">   \<strong>VLSI Design | CMOS Circuit Design | Synopsys Custom Compiler\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Domain-VLSI%20Design-blue](https://img.shields.io/badge/Domain-VLSI%20Design-blue)" />   \<img src="[https://img.shields.io/badge/Technology-CMOS-green](https://img.shields.io/badge/Technology-CMOS-green)" />   \<img src="[https://img.shields.io/badge/Logic-2%3A1%20MUX-orange](https://img.shields.io/badge/Logic-2%3A1%20MUX-orange)" />   \<img src="[https://img.shields.io/badge/EDA-Synopsys-red](https://img.shields.io/badge/EDA-Synopsys-red)" /> \</p>

---

## 1. Aim

To design and implement a 2:1 Multiplexer (MUX) using CMOS technology in Synopsys EDA tools and verify its functionality through transient simulation and waveform analysis.

## 2. Introduction

A Multiplexer (MUX) is a combinational digital circuit that selects one input from multiple input signals and transfers the selected input to a single output line.

A 2:1 Multiplexer consists of:

- Two data inputs: D0 and D1.
- One select input: S.
- One output: Y.

The select signal determines which data input is connected to the output.

### Working Principle

- When S = 0, the output follows D0.
- When S = 1, the output follows D1.

## 3. Boolean Expression

The Boolean expression of a 2:1 Multiplexer is:

[
Y = \overline{S}D_0 + SD_1
]

Where:

| Symbol | Description                |
| ------ | -------------------------- |
| Y      | Output                     |
| D0     | First data input           |
| D1     | Second data input          |
| S      | Select input               |
| S̅     | Complement of select input |

## 4. Truth Table

| S | D0 | D1 | Y |
| - | -- | -- | - |
| 0 | 0  | 0  | 0 |
| 0 | 0  | 1  | 0 |
| 0 | 1  | 0  | 1 |
| 0 | 1  | 1  | 1 |
| 1 | 0  | 0  | 0 |
| 1 | 0  | 1  | 1 |
| 1 | 1  | 0  | 0 |
| 1 | 1  | 1  | 1 |

**Observation:** The output follows D0 when S = 0 and follows D1 when S = 1.

## 5. Logic Circuit Implementation

The 2:1 Multiplexer can be implemented using three 2-input NAND gates and one NOT gate.

### NAND Gate Implementation

Using De Morgan's theorem:

[
N_1 = \overline{D_0\overline{S}}
]

[
N_2 = \overline{D_1S}
]

[
Y = \overline{N_1N_2}
]

Therefore,

[
\boxed{Y = \overline{S}D_0 + SD_1}
]

### Block-Level Architecture

```text
             ┌─────────┐
 S ─────────►│   NOT   │──── S̅
             └─────────┘

 D0 ───────────────┐
                   ▼
                ┌────────┐
 S̅ ────────────►│ NAND 1 │──── N1
                └────────┘

 D1 ───────────────┐
                   ▼
                ┌────────┐
 S ─────────────►│ NAND 2 │──── N2
                └────────┘

 N1 ──────────────┐
                  ▼
               ┌────────┐
 N2 ──────────►│ NAND 3 │──── Y
               └────────┘
```

## 6. CMOS Transistor-Level Implementation

The circuit is implemented using complementary MOS (CMOS) technology.

The design consists of:

- One CMOS inverter to generate the complemented select signal.
- Two CMOS NAND gates for the data selection stages.
- One CMOS NAND gate for the final output stage.

### CMOS Inverter

The inverter consists of:

- One PMOS transistor.
- One NMOS transistor.

The PMOS transistor forms the pull-up network, while the NMOS transistor forms the pull-down network.

### CMOS 2-Input NAND Gate

Each NAND gate consists of:

- Two PMOS transistors connected in parallel.
- Two NMOS transistors connected in series.

### Transistor Count

| Component     |  PMOS |  NMOS |  Total |
| ------------- | ----: | ----: | -----: |
| CMOS Inverter |     1 |     1 |      2 |
| NAND Gate 1   |     2 |     2 |      4 |
| NAND Gate 2   |     2 |     2 |      4 |
| NAND Gate 3   |     2 |     2 |      4 |
| **Total**     | **7** | **7** | **14** |

**Total number of transistors: 14 MOSFETs.**

## 7. Software and Tools Required

| Tool                     | Purpose                                |
| ------------------------ | -------------------------------------- |
| Synopsys Custom Compiler | CMOS schematic design                  |
| Synopsys PrimeWave       | Simulation setup and waveform analysis |
| Synopsys PrimeSim HSPICE | Circuit simulation                     |
| CMOS PDK                 | NMOS and PMOS device models            |
| Linux Operating System   | EDA tool execution                     |

## 8. Design Procedure

### Step 1: Library Creation

1. Launch Synopsys Custom Compiler.
2. Create a new design library.
3. Associate the library with the available CMOS Process Design Kit (PDK).
4. Create a new cell named `MUX2_1`.
5. Select the schematic view.

### Step 2: Component Selection

Select the following components from the technology library:

- PMOS transistors.
- NMOS transistors.
- VDD supply.
- Ground (GND).
- Input voltage sources.
- Output pins.

### Step 3: CMOS Schematic Design

1. Construct the CMOS inverter using one PMOS and one NMOS transistor.
2. Construct NAND Gate 1 using two PMOS and two NMOS transistors.
3. Construct NAND Gate 2 using two PMOS and two NMOS transistors.
4. Construct NAND Gate 3 using two PMOS and two NMOS transistors.
5. Connect the gates according to the Boolean expression.
6. Connect PMOS sources and bodies to VDD.
7. Connect NMOS sources and bodies to GND.
8. Connect the output terminal Y.

### Step 4: Input Connections

Provide the following input signals:

- D0 – First data input.
- D1 – Second data input.
- S – Select input.

Connect suitable voltage sources to the input terminals.

### Step 5: Schematic Verification

1. Check all transistor connections.
2. Verify power supply and ground connections.
3. Check input and output terminals.
4. Run the schematic check.
5. Correct any errors before simulation.

## 9. Simulation Procedure

1. Launch Synopsys PrimeWave Design Environment.
2. Select PrimeSim HSPICE as the simulator.
3. Create a simulation testbench.
4. Configure transient analysis.
5. Set the supply voltage according to the selected CMOS PDK.
6. Configure the input pulse sources.
7. Set rise time, fall time, pulse width and period.
8. Configure the simulation stop time.
9. Select D0, D1, S and Y for waveform analysis.
10. Run the simulation.
11. Observe and verify the output waveform.

## 10. Expected Simulation Results

The transient simulation should verify the correct operation of the 2:1 Multiplexer.

| Select Input (S) | Selected Data Input | Output |
| ---------------- | ------------------- | ------ |
| 0                | D0                  | Y = D0 |
| 1                | D1                  | Y = D1 |

The output follows the selected input according to the select signal, with the propagation delay of the CMOS circuit.

## 11. Applications

2:1 Multiplexers are widely used in:

1. Digital data selection.
2. Communication systems.
3. Processor data paths.
4. Arithmetic and Logic Units (ALUs).
5. Digital switching circuits.
6. Control and routing circuits.
7. Memory addressing and data selection.

## 12. Advantages

- Simple circuit architecture.
- Low static power consumption in ideal CMOS operation.
- High noise immunity.
- Suitable for digital integrated circuit design.
- Easy to expand into larger multiplexer architectures.

## 13. Result

Thus, the 2:1 Multiplexer was designed and implemented using CMOS technology in Synopsys EDA tools. The transient simulation was used to verify the functionality of the circuit. The output followed the selected input according to the select signal, confirming the expected operation of the 2:1 Multiplexer.

---

## 14. References

1. Synopsys Custom Compiler Documentation.
2. Synopsys PrimeWave Design Environment Documentation.
3. CMOS VLSI Design – Neil H. E. Weste and David Money Harris.
4. Digital Design – M. Morris Mano.
5. CMOS Process Design Kit (PDK) Documentation.

---

\<p align="center">
&#x20; \<strong>VLSI Design – Experiment 03\</strong>\<br>
&#x20; \<sub>Design and Implementation of 2:1 Multiplexer Using Synopsys EDA Tools\</sub>
\</p>
