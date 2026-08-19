# MERL DLD Circuits

Digital Logic Design lab circuits developed as part of MERL coursework. 
Includes Logisim schematic designs and their equivalent Verilog implementations 
for a range of adder and flip-flop circuits, from basic building blocks to 
composite multi-bit designs.

## Contents

**Logisim Project**
- `MERL_DLD_Circuits.circ` — contains all circuits listed below, including shared sub-circuit dependencies (e.g. 32-bit adders built from smaller adder blocks).

**Circuits Included**
1. Full Adder
2. 2-Bit Adder
3. Half Adder
4. 32-Bit Adder
5. Flip Flop
6. 32-Bit Flip Flop
7. 1-Bit 32-Input Adder
8. 32-Bit 2-Input Adder
9. 4-Bit Adder
10. 16-Bit Adder (built using four 4-bit adders)
11. 32-Bit Adder (built using two 16-bit adders)

**Verilog Implementations**
- Equivalent `.v` files for the circuits above, mirroring the Logisim designs.

## Tools Used
- Logisim (schematic design and simulation)
- Verilog HDL (RTL implementation)

## Notes
Composite circuits (e.g. 16-bit and 32-bit adders) reuse smaller adder blocks 
as sub-circuits within the same Logisim project to avoid duplication and 
maintain consistent logic across designs.
