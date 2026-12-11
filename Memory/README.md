# Overview

Place holder for overview of User RAM, SYSTEM RAM and Code RAM.

## Instruction Memory

< todo >


## Data Memory

< todo >

## Interrupt Vectors

# Supervisor Mode

Once I have a working prototype I will look at adding a supervisor mode which will require changing the way Instruction Memory is accessed.

Note: Still just an idea stage!

# Memory Management Unit

Build the MMU as a small combinational/sequential TTL subsystem that sits between the CPU bus and physical Data Memory and implements:

- Address translation / banking (translate CPU 16-bit addresses into wider physical addresses or bank selects).
- Protection / mode control (a supervisor/user bit and gated chip-selects).
- Optional caching or page/segment registers (small registers or flip‑flops to hold bank/segment IDs).
- Bus timing / wait control to stretch accesses when the MMU needs more time.

Design components (TTL-friendly)

Bus interface glue

Latches for address lines (if you need to hold or modify high bits).
Bus transceivers (e.g., 74xx245) for data direction control.
Decode combinational logic for chip selects (74xx series gates, decoders).
Banking / translation registers

Small parallel-load registers (74xx173 or 74xx574 equivalents) to hold bank/segment IDs or high-order address bits.
Use multiplexers (74xx157/157A or 74xx151) to select between CPU high-order bits, bank register outputs, or direct signals from ROM.
Protection / mode logic

A flip flop driven by a privileged store instruction or dedicated control port to represent supervisor/user.
Gate the chip-select outputs with the mode signal to block certain mappings in user mode.
Timing & wait control

If fetching from a slow external medium, assert the CPU WAIT (or hold line) using an open-collector output (TTL transistor driver) until the memory data is ready.
Use counters (74xx193) or state machines (74xx161 + gates) to handle multi-cycle transactions if necessary.
Optional cache / small SRAM

A 64KB SRAM used as a cache that is mapped to the CPU address space; use tag RAM (small dual-ported or TTL-register bank) to track which physical bank is cached.
TTL comparators (e.g., 74xx688) can compare tag registers to requested bank ID.
Implementation pattern (step-by-step, TTL)
Define your mapping model — banking (high-order bits), segmentation, or pages. Start small (e.g., 8‑bit bank register => 64 banks of 64KB).
Add bank registers that can be written by the CPU through a fixed I/O address (use the bus cycles to detect writes to that address and load the register).
Build address multiplexer: high-order physical address = if (mapped_region) then {bank_register, cpu_low_bits} else CPU_address. Implement with multiplexers and gates.
Gate chip selects: wire chip selects through logic that examines both the mapped physical address and the supervisor bit.
Implement WAIT/READY: when the MMU needs to perform a refill (e.g., load new bank into SRAM), assert WAIT and perform the background transfer; deassert when ready.
Add minimal tag/comparator if you cache bank contents to avoid unnecessary refills.
Tips & alternatives
Start with bank switching rather than full page tables — it's far simpler in TTL and was used successfully in many 8‑bit systems (WDC 65816, 8086 segmentation, Z8001).
Use PAL/GAL or CPLD for the glue logic if TTL gate-count grows. The design is conceptually TTL but PAL/CPLD dramatically reduces wiring and timing headaches.

Keep supervisor/user simple: a single dedicated I/O write that sets a latch is usually enough for a hobby MMU.
