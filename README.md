
# Experiment No. 03 – Design and Implementation of 2:1 MUX Using Synopsys EDA Tools

## 1. Aim

To design and implement a 2:1 Multiplexer (MUX) using CMOS technology in Synopsys EDA tools and verify its functionality through transient analysis.

## 2. Tools Required

- **Synopsys Custom Compiler** – CMOS schematic design.
- **Synopsys PrimeWave Design Environment** – Simulation setup and waveform analysis.
- **Synopsys PrimeSim HSPICE** – Circuit simulation.
- **Process Design Kit (PDK)** – CMOS technology library (e.g., 180 nm or 45 nm).
- **Computer System** – Linux-based operating system with a minimum of 4 GB RAM.

## 3. Theory

A multiplexer (MUX) is a combinational logic circuit that selects one of multiple input signals and transfers the selected input to a single output line.

A 2:1 multiplexer consists of:

- Two data inputs (A and B).
- One select input (S).
- One output (Y).

The select input determines which data input is connected to the output.

- When **S = 0**, input A is selected.
- When **S = 1**, input B is selected.

## 4. Boolean Expression

The Boolean expression of a 2:1 multiplexer is:

$$
\boxed{Y = \overline{S}A + SB}
$$

Where:

- A, B = Data inputs
- S = Select input
- Y = Output
- $\overline{S}$ = Complement of select input

## 5. Truth Table

| Select (S) | Input A | Input B | Output Y |
|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

## 6. Circuit Diagrams

### 6.1 Logic Diagram of 2:1 MUX

The circuit can be represented using NOT, AND and OR gates.

```text
                  S
                  |
               +------+
               | NOT  |
               +------+
                  |
                 S̅
                  |
A --------------- AND --------+
                               |
                               OR -------- Y
                               |
B --------------- AND --------+
                  |
                  S
```

### 6.2 NAND Gate Implementation

A 2:1 MUX can be implemented using three NAND gates and one NOT gate.

```text
             +-------+
S ---------->|  NOT  |------ S̅
             +-------+

A ------------------+
                    |
                    v
                +-------+
S̅ ------------>| NAND  |------ X1
                +-------+

B ------------------+
                    |
                    v
                +-------+
S -------------->| NAND  |------ X2
                +-------+

X1 -----------------+
                    |
                    v
                +-------+
X2 ------------>| NAND  |------ Y
                +-------+
```

**Boolean Verification:**

First NAND gate:

$$
X_1 = \overline{A\overline{S}}
$$

Second NAND gate:

$$
X_2 = \overline{BS}
$$

Third NAND gate:

$$
Y = \overline{X_1X_2}
$$

Substituting the values:

$$
Y = \overline{\overline{A\overline{S}}\cdot\overline{BS}}
$$

Applying De Morgan's theorem:

$$
\boxed{Y = \overline{S}A + SB}
$$

Therefore, the Boolean expression is verified.

### 6.3 CMOS Transistor-Level Circuit

The CMOS implementation consists of:

**Pull-Up Network (PUN):**
- Four PMOS transistors.
- Provides a path from VDD to the intermediate logic node.

**Pull-Down Network (PDN):**
- Four NMOS transistors.
- Provides a path from the intermediate logic node to GND.

**Output Stage:**
- A CMOS inverter is connected to the intermediate logic node.
- The inverter provides the final output Y.

Transistor labels:

| Network | Transistors |
|---|---|
| PMOS | P1, P2, P3, P4 |
| NMOS | N1, N2, N3, N4 |
| Supply | VDD |
| Ground | GND |
| Output | Y |

### 6.4 Circuit Diagram

![CMOS Circuit Diagram](images/circuit-diagram.jpg)

## 7. Procedure

1. Open the Synopsys Custom Compiler environment.
2. Create a new design library.
3. Associate the library with the appropriate CMOS technology PDK.
4. Create a new schematic cell view.
5. Select the required PMOS and NMOS transistors from the technology library.
6. Connect the transistors to form the CMOS pull-up and pull-down networks.
7. Connect the input terminals A, B and select signal S.
8. Connect VDD and GND to the respective supply terminals.
9. Connect DC voltage sources and pulse voltage sources (VPULSE) to provide the input signals.
10. Check the schematic for errors and verify all electrical connections.
11. Open Synopsys PrimeWave Design Environment.
12. Select PrimeSim HSPICE as the simulator.
13. Configure transient analysis and set the simulation parameters.
14. Run the simulation.
15. Observe the output waveform and verify the results using the truth table.

## 8. Transient Response Setup

Configure the transient simulation using the following signals:

| Parameter | Description |
|---|---|
| Input 1 | A |
| Input 2 | B |
| Select | S |
| Output | Y |
| Analysis Type | Transient Analysis |
| Stop Time | 600 ns |

The input signals are applied using pulse voltage sources (VPULSE).

The simulation is performed to observe the output response for different combinations of input and select signals.

### Transient Response Setup Diagram

![Transient Response Setup](images/transient-setup.png)

## 9. Simulation

The CMOS schematic is designed using Synopsys Custom Compiler.

The simulation is configured in Synopsys PrimeWave Design Environment using PrimeSim HSPICE.

The transient analysis is performed to verify the switching behaviour of the 2:1 multiplexer.

### Simulation Steps

1. Create the CMOS schematic.
2. Connect the input and output terminals.
3. Configure the voltage sources.
4. Set transient analysis parameters.
5. Run the simulation.
6. Open the waveform viewer.
7. Observe the input and output waveforms.

### Schematic of 2:1 MUX

![2:1 MUX Schematic](images/mux-schematic.png)

## 10. Output – Transient Analysis

![Transient Analysis Output](images/transient-output.png)

### Waveform Observations

The transient waveform contains four signals:

| Waveform | Signal |
|---|---|
| Red | Input A |
| Purple | Input B |
| Green | Select S |
| Yellow | Output Y |

- When S = 0, output Y follows input A.
- When S = 1, output Y follows input B.
- The output changes according to the select signal.
- The simulated output verifies the expected multiplexer operation.

## 11. Result

Thus, the 2:1 Multiplexer was successfully designed and implemented using CMOS technology in Synopsys EDA tools.

The transient analysis waveform verified the correct operation of the circuit, and the output followed the selected input according to the Boolean expression:

$$
\boxed{Y = \overline{S}A + SB}
$$

## 12. Important Viva Questions

**1. What is a multiplexer?**

A multiplexer is a combinational logic circuit that selects one input from multiple inputs and transfers it to a single output.

**2. How many select lines are required for a 2:1 MUX?**

One select line.

**3. What is the Boolean expression of a 2:1 MUX?**

$$
Y = \overline{S}A + SB
$$

**4. What happens when S = 0?**

Input A is selected.

**5. What happens when S = 1?**

Input B is selected.

**6. What is CMOS?**

CMOS stands for Complementary Metal-Oxide-Semiconductor. It uses both PMOS and NMOS transistors.

**7. What is the function of PMOS?**

PMOS transistors form the pull-up network and provide a connection towards VDD.

**8. What is the function of NMOS?**

NMOS transistors form the pull-down network and provide a connection towards GND.

**9. What is transient analysis?**

Transient analysis studies the time-dependent behaviour of a circuit.

**10. What is the purpose of Synopsys PrimeWave?**

It is used to configure simulations and analyse circuit waveforms.

---

**Experiment No.:** 03

**Title:** Design and Implementation of 2:1 MUX Using Synopsys EDA Tools

**Verification:** Transient Analysis

**Final Boolean Expression:**

$$
\boxed{Y = \overline{S}A + SB}
$$
