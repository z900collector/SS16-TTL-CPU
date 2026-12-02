# Program Counter

## Overview

The program counter (PC) is 16 bits wide and designed around 74F161 counter chips, this particular chip selection may change to 74F193 however the primary function is to count up.

The PC features a 16 bit adder to enable relative branching to be applied to the PC.

## Key points

- On a reset the counters start at 0
- The counters are 16 bits wide, there for 4 counter chips are required.
- To jump to a new location, the PC is reloaded from a latch.
- For relative branches, 74F283 Adder chips add the displacement and reload the counters.
- Basic design built on a breadboard but under review.

## Draft Design

![Draft PC Design](/Program_Counter/media/PC-Draft-2026-12-02.png?raw=true)


**Updated 2026-12-02**
