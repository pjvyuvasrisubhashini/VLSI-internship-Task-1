# VLSI INTERNSHIP – TASK 01
## Digital Controller – Logic Specification, Verilog Implementation and Validation

**Internship Domain:** VLSI Design  
**Task Number:** Task 01  
**Project Type:** Digital Logic Design  
**Hardware Description Language:** Verilog HDL  
**Simulation Tool:** Intel Quartus II  

---

## 1. Project Overview

The Digital Controller is a combinational logic design developed as part of the VLSI Internship – Task 01.

The main objective of this project is to analyse the supplied practice dataset, identify the relationship between input and output signals, derive the Boolean logic equation, implement the design using Verilog HDL, and validate its functionality through simulation.

The controller consists of four input signals: Reset (R), Enable (E), Input A and Input B. It generates a single output signal based on the specified input conditions.

The output becomes HIGH only when Reset is LOW and all the remaining inputs are HIGH. For every other input combination, the output remains LOW.

This project demonstrates the fundamental concepts of digital logic design, Boolean algebra, truth table analysis, Verilog programming and functional verification.

---

## 2. Project Objectives

- Analyse the supplied practice data.
- Identify the input-output relationships.
- Develop a complete truth table containing all 16 input combinations.
- Derive the Boolean logic equation.
- Understand combinational logic implementation.
- Implement the digital controller using Verilog HDL.
- Compile and simulate the design using Intel Quartus II.
- Validate the output using selected test cases.
- Compare expected and observed simulation results.

---

## 3. Logic Specification

### 3.1 Input Signals

| Signal | Description |
|---|---|
| R | Reset Input |
| E | Enable Input |
| A | Input Signal A |
| B | Input Signal B |

### 3.2 Output Signal

| Signal | Description |
|---|---|
| Y | Controller Output |

### 3.3 Output Conditions

The output becomes HIGH (1) only when all the following conditions are satisfied:

1. Reset (R) = 0
2. Enable (E) = 1
3. Input A = 1
4. Input B = 1

If any one of these conditions is not satisfied, the output remains LOW (0).

---

## 4. Boolean Logic Derivation

Based on the supplied practice data, the output is HIGH only for the input combination:

**R = 0, E = 1, A = 1, B = 1**

The derived Boolean expression is:

### Boolean Equation

**Y = R' · E · A · B**

Where:

- R' represents the complement of Reset.
- E represents the Enable input.
- A represents Input A.
- B represents Input B.
- (·) represents the AND operation.

### Logic Interpretation

The controller performs a NOT operation on the Reset signal, followed by an AND operation with the Enable, A and B inputs.

All four conditions must be satisfied simultaneously to produce a HIGH output.

---

## 5. Truth Table Analysis

The truth table was developed using all possible combinations of the four binary input signals.

**Total Input Combinations = 2⁴ = 16**

### Complete Truth Table

| Test Case | R | E | A | B | Expected Y |
|---|---|---|---|---|---|
| T01 | 0 | 0 | 0 | 0 | 0 |
| T02 | 0 | 0 | 0 | 1 | 0 |
| T03 | 0 | 0 | 1 | 0 | 0 |
| T04 | 0 | 0 | 1 | 1 | 0 |
| T05 | 0 | 1 | 0 | 0 | 0 |
| T06 | 0 | 1 | 0 | 1 | 0 |
| T07 | 0 | 1 | 1 | 0 | 0 |
| T08 | 0 | 1 | 1 | 1 | 1 |
| T09 | 1 | 0 | 0 | 0 | 0 |
| T10 | 1 | 0 | 0 | 1 | 0 |
| T11 | 1 | 0 | 1 | 0 | 0 |
| T12 | 1 | 0 | 1 | 1 | 0 |
| T13 | 1 | 1 | 0 | 0 | 0 |
| T14 | 1 | 1 | 0 | 1 | 0 |
| T15 | 1 | 1 | 1 | 0 | 0 |
| T16 | 1 | 1 | 1 | 1 | 0 |

### Truth Table Observation

- Only T08 produces a HIGH output.
- T08 satisfies all the required input conditions.
- The remaining 15 combinations produce LOW output.
- When Reset = 1, the output remains LOW regardless of the other inputs.

---

## 6. Design Assumptions

### 6.1 Reset Assumption

Reset is assumed to be an active-HIGH signal based on the supplied data.

When Reset = 1, the output is forced LOW.

### 6.2 Logic Type

The inferred design is a combinational logic circuit.

The output depends only on the present input values.

### 6.3 Clock Requirement

No clock signal is required for this combinational implementation.

---

## 7. Verilog HDL Implementation

The digital controller was implemented using Verilog Hardware Description Language.

### 7.1 Verilog Source Code

```verilog
module design_controller(
    input rst,
    input a,
    input b,
    input en,
    output out
    );
    assign out=(~rst)& en & a & b;
endmodule
```

### 7.2 Code Explanation

**Module Declaration:**

`design_controller` defines the digital controller module.

**Input Ports:**

- `rst` – Reset input.
- `a` – First input signal.
- `b` – Second input signal.
- `en` – Enable input.

**Output Port:**

- `out` – Final controller output.

**Logic Assignment:**

`assign out=(~rst)& en & a & b;`

- `~rst` performs the NOT operation on Reset.
- `&` performs the AND operation.
- `assign` continuously assigns the logic result to the output.

The output becomes HIGH only when Reset is LOW and all other inputs are HIGH.

---

## 8. Simulation and Functional Verification

The Verilog design was compiled and simulated using Intel Quartus II.

The simulation waveform was examined to verify the output behaviour against the expected results derived from the truth table.

### 8.1 Validation Test Cases

Three test cases were recorded in the supplied validation sheet.

| Test Case | Input Condition | Expected Output | Observed Output | Result |
|---|---|---|---|---|
| T08 | R=0, E=1, A=1, B=1 | 1 | 1 | PASS |
| T01 | R=0, E=0, A=0, B=0 | 0 | 0 | PASS |
| T16 | R=1, E=1, A=1, B=1 | 0 | 0 | PASS |

### 8.2 Validation Results

**T08 – Normal Valid Input**

All required input conditions are satisfied. The output becomes HIGH.

**T01 – Enable Disabled**

The Enable input is LOW. Therefore, the output remains LOW.

**T16 – Reset Active**

The Reset input is HIGH. Therefore, the output remains LOW.

All three selected test cases produced the expected outputs.

---

## 9. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Verilog HDL | Digital logic implementation |
| Intel Quartus II | Compilation and simulation |
| Google Sheets | Truth table and validation data analysis |
| Microsoft Word | Technical documentation |
| GitHub | Project documentation and repository management |

---

## 10. Skills and Concepts Learned

### Digital Logic Design
Understanding the relationship between input signals and output behaviour.

### Boolean Algebra
Deriving Boolean expressions from specified logic conditions.

### Truth Table Analysis
Analysing all possible binary input combinations.

### Verilog HDL Programming
Implementing digital logic using hardware description language.

### Combinational Logic
Understanding circuits whose outputs depend on current input conditions.

### Simulation and Verification
Examining simulation results and validating expected output behaviour.

### Technical Documentation
Preparing structured project documentation and validation reports.

---

## 11. Project Outcome

The Digital Controller was successfully specified and implemented using Verilog HDL.

The complete 16-input combination truth table was analysed, and the Boolean equation was derived from the supplied practice data.

The design was compiled and simulated using Intel Quartus II. Three selected test cases (T08, T01 and T16) were validated, and their expected outputs matched the observed outputs.

The project demonstrates the basic digital design workflow, including logic specification, Boolean expression derivation, Verilog implementation and simulation-based functional verification.

---

## 12. Conclusion

The VLSI Internship Task 01 provided practical exposure to the fundamentals of digital controller design.

The project involved analysing input conditions, developing a truth table, deriving the Boolean expression and implementing the corresponding logic using Verilog HDL.

The implementation was simulated using Intel Quartus II, and the selected validation test cases confirmed the expected logic behaviour.

Overall, this task strengthened the understanding of combinational logic design, Boolean algebra, Verilog HDL programming, truth table analysis and functional verification, providing a foundation for advanced VLSI design concepts.

---

## 13. Project Information

- **Internship Domain:** VLSI Design
- **Task:** Task 01
- **Project:** Digital Controller
- **Implementation Language:** Verilog HDL
- **Simulation Tool:** Intel Quartus II
- **Design Category:** Combinational Logic
- **Verification:** Truth Table and Simulation

---

**#VLSI #VerilogHDL #DigitalLogicDesign #CombinationalLogic #BooleanAlgebra #IntelQuartus #DigitalController #RTLDesign #FunctionalVerification #ECE**
