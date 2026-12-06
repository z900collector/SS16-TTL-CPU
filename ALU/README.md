# ALU Design 

Draft Notice - This is some thoughts on a 16-Bit ALU for the SS16 TTL CPU

## Overview

I've been looking at how a typical ALU works but without using the obsolete 74LS181 or similar style chip. 

The SS16 has five (5) ALU's all up. Four of them reside in [Registers](/Registers) R0 to R3 while the other ALU is the "Primary" ALU used for maths operations.
The Register based ALU's were to provide shift, rotate and bitwise ALU operations. 

The primary ALU attached to [RBUS](/Registers/DBUS.md) and [DBUS](/Registers/DBUS.md) performs mathematical operations and the result goes into Register R7.

Implementing basic bitwise logic on 16-bits takes around 2 dozen TTL chips. In researching ALU design I found there are several ways to implement them.


### Approach 1 - raw TTL

In this design, all four operations execute in parallel across the 16 bits, and a 4-to-1 multiplexer selects the desired result using a 2 select lines.

This requires 4 chips per operation (4 gates for 4 bits is 4 chips = 16 bits):
- AND (4 chips): 74F08 (Quad 2-input AND)
- OR (4 chips): 74F32 (Quad 2-input OR)
- NOR (4 chips): 74F02 (Quad 2-input NOR)
- XOR (4 chips): 74F86 (Quad 2-input XOR)
- Multiplexor (8 chips): 74F153 (Dual 4-to-1 Multiplexer — 2 bits per chip by 8 chips = 16 bits)
Droping the 4 74F02 NOR chips by inverting the 74F32 OR outputs with 74F04 hex inverters—saving 1 chip—though it adds one extra gate delay to the NOR path.)

Total number of TTL IC's is 24 (or 23 if deriving NOR from OR + NOT).

Propagation Delay (74F series): ~4–5 ns (gate) + ~7–9 ns (MUX) = ~11–14 ns total.

### Approach 2 - Using Muliplexors

The idea of using 74F153 Multiplexors results in 16 IC's + some controlling logic (74F04 Hex Inverter and a single AND gate from a 74F08 (It has 4 of them.

This drops the count down and if the 74xx153 had two sets of A/B select lines it would be significant.

#### Circuit Simulations

The Mux idea is surprisingly simple, below is the AND and OR logic shown using an 8 bit version:

First a bitwise AND, A and B are fed into the select lines for each bit and the operation decode logic show set to 00, the logic set the Function line logic, and this sets the inputs to the MUX, The Y line then outputs the corresponding result.

When Bit 7 is set to 1 on both A & B, the Y(7) output will be 1 because the AND has set C3 on all mux's to 1. 

![S16-TTL-CPU](media/Multiplexor-8-AND.png?raw=true)

For the OR operation, the operation logic has set C1,2 &3 to 1 but C0 is 0, so any A or B line set to 1 will output C1-3, so a 1 appears on the corresponding Y output. when both the A & B bit is 0, C0 is chosen and its set to 0 so a 0 is output on Y for that bit.

![S16-TTL-CPU](media/Multiplexor-8-OR.png?raw=true)

## Other functions

Additional research has lead me to also add some additional logic for:

* 16 bit Comparator using 74HC85 chips or just use a pair of 74F521 to test for equality.
* Shift / Rotate logic using Multiplexors (74F153).
* Shifter and MUX's would select MSB/LSB, 0, 1 or Carry into the appropriate end of the shift latch


## Research

- http://www.6502.org/users/dieter/
- http://www.6502.org/users/dieter/tarch/tarch_4.htm
