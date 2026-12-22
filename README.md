VLSI DESIGN INTERNSHIP – TASK 01: SPECIFY LOGIC

1. PROJECT OVERVIEW

This project involves analysing and implementing the logic of a digital controller using Verilog HDL.

2. INPUT AND OUTPUT SIGNALS

Signal - Description
Reset - Active-high reset
Enable - Enables the operation
Input A - First input
Input B - Second input
Output - Result of the logic operation

3. LOGIC SPECIFICATION

The output becomes HIGH only when Reset is LOW and Enable, Input A and Input B are HIGH.

Boolean Equation:

Y = (~Reset) & Enable & A & B

4. RESET AND CLOCK ASSUMPTIONS

- Reset is assumed to be active-high.
- When Reset = 1, Output = 0.
- The supplied dataset does not specify clock behaviour.
- The inferred logic is combinational and does not require a clock.

5. VERILOG IMPLEMENTATION

The Boolean logic was implemented using Verilog HDL.

module design_controller(
    input rst,
    input a,
    input b,
    input en,
    output out
);

assign out = (~rst) & en & a & b;

endmodule

6. SIMULATION AND VALIDATION

- Tool used: Intel Quartus II.
- The Verilog design was compiled and simulated.
- Simulation waveforms were examined to verify the output.
- Validation cases were recorded in the validation sheet.

7. TOOLS USED

- Verilog HDL
- Intel Quartus II
- Google Sheets
- Microsoft Word

8. CONCLUSION

The digital controller logic was specified using a truth table and Boolean equation, implemented using Verilog HDL and verified through simulation.
