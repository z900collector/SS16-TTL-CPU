# SS16-TTL-CPU

{:toc}

An attempt at designing and building a RISC inspired 16 bit superscalar TTL CPU using 74 series TTL Logic.

**Note:** This project is still in draft stage, minimal working hardware and minimal circuit diagrams have been produced yet!

# Introduction

I have been inspired to design this TTL based CPU after decades of building and writting code for embedded systems. I started in 1976 when the z80 came out and worked on a range of CPU's up till the around the 2000's when I focused on my Systems Engineering career and left smaller processors behind. In 2024 I saw a TTL CPU page and was wrapped, prior to starting this design I researched all the available designs on the Internet to get a clear view of what has been built before, an understanding of the history of TTL Home Brew Computers and the philosophy that motivates people to spend a huge amount of hours and brain power on designing and building these projects.

# The current state of most TTL CPU Projects

Having studied a huge range of 8/16 and the odd 32-bit TTL projects on offer, I decided to do something more advanced than the current designs. 

Most simple TTL CPU designs have the following:

* A single data bus
* A single control unit
* EPROM/EEPROM based microcode design
* Single Instruction Register (IR)
* Basic latched registers
* Stack Pointer RAM shared with general RAM.
* Limited memory range
* Fixed Machine Cycle times (i.e. T0 - T1 - T2 -T3 etc) for ALL instructions.
* Slightly more advanced designs have a modified Harvard Architecture. With separate RAM and EPROM address spaces.
* Low clock frequency typical < 4MHz

However, there are huge bottlenecks in these designs, **they do work and work well** for what they are, but I wanted something:

* Faster >10Mhz <50Mhz
* More sophisticated design (take as many features from RISC based designs) and
* More modular in it's design, think "Functional Units".
* Pipelined and parallel operations where possible.
* Easy to increase the ISA capabilities without having to burn EEPROMS.
* Pure 74xx series chips, no PLA, FPGA etc

## The Issues with current designs

In basic point form, the issues that are common to most TTL CPU designs are:

- EPROMs have delay times of upwards of 100-150ns or worse thus limiting clock timing.
- Single Bus designs cause a bottleneck, particularly with ALU operations.
- ALU operations utilizing the obsolete [74181](https://www.ti.com/lit/ds/symlink/sn54ls181.pdf) - PDF.
- Most have a single sequential Instruction Fetch -> Decode -> Execute phase with no overlap.
- Single control unit with complex control line distribution. In most cases the need for more control signals means adding more EPROMS to breakout the individual signals.
- Registers as basic latches without any additional logic capability.
- RAM, Code and Stack in one address space.

Some concessions:

* The [74283](https://www.ti.com/lit/gpn/SN54S283) 4-bit binary adder is still manufactured and easy to obtain, so this is acceptable to me.

There are some slightly more advanced designs, that have one or more of these features:

- An ALU bus directly connected to some of the system registers.
- Registers implemented using counter chips allowing Increment / Decrement operations.
- ALU implemented as logic gates with mux chips removing the reliance on vintage End of life (EOL) chips like the 74LS181
- Dual stage Pipeline with simple logic decoding.
- Dual bus support - limited but still usable.
- MMU like features to address memory beyond 16-bit Address Bus range.

## Philosophical Goals

- Maximise the use 74 series TTL chips where possible in the core CPU design and implementation. 
- Aim for a clean and elegant circuit design where possible.
- As RISC like as possible.
- Clean/Uniform instruction set design.
- Modular approach rather than central control - "Functional Units"
- Modified Harvard Architecture - separate code, Stack and User RAM.
- Well defined register usage similar to RISC-V and MIPs but not a direct implementation of them.
- Implement Interrupts.

Most designs have similar goals to this so it fits within the Home Brew TTL Computer design ideals.

# Block Diagram 

Note: Still in design stage!

## Key Points

- Design is based on the idea that the Data bus a.k.a [DBUS](/Registers/DBUS.md) is for fetching and pushing instructions into the instruction pipelines as fast as possible.
- User RAM access is via the [RBUS](/Registers/RBUS.md) not the [DBUS](/Registers/DBUS.md) so instruction fetch can occur as data is writen to user RAM.
- Grouping Instructions allows pipeline based decoding and a priority STALL/BUSY design can force lower pipelines to wait so that "Hazards" do not occur.
- Overlap of instruction decoding can occur.
- Implement [Functional Units](Functional_Units.md). 

![SS16-TTL-CPU](/media/Block-Diagram-2026-12-01.png?raw=true)

# CPU Features

In order to make the CPU faster, the design will need to implement a degree of parallelism and eliminate the slowest components, particulary EPROMS. 

To avoid the path of CISC designs (think instruction bloat), the CPU needs to implement as many features of a RISC platform. To help achieve this, I have a fixed format Instruction Set Architecture (ISA) with 8 bits for instructions and 8 bits shared between Register based instructions, I/O instructions and special purpose instructions. See [SS-16 ISA](/ISA).

To perform data writes simultaneously to code fetches, the CPU needs to implement a modified [Harvard Architecture](https://en.wikipedia.org/wiki/Harvard_architecture) design with a separate code and RAM space. Moving data from Code Memory to a Register can be achieved using the [MR](/ISA/isa.md#MR) instruction where as [LD](/ISA/isa.md#LD) and [ST](/ISA./isa.md#ST) instructions Load and Store to RAM

For something different, the Stack space will also have it's own RAM space separate to code and User space.

The following topics are where performance can be improved allowing multiple tasks to be performed within the same clock cycles and reducing bottlenecks in the overall design:

## RAM

Fast 8-bit Static Ram is available with typical access times of 10ns. For example the MCM6926A from NXP (Motorola), offers 128K x 8 organization with access times of 8, 10, 12, or 15 ns.

## Data Busses

Rather than a single data bus, this design uses two data buses, the conventional Data Bus (referenced as [DBUS](/Registers/DBUS.md) in the design) and a separate register bus called [RBUS](/Registers/RBUS.md) for register-to-register, register-to-RAM, PUSH & POP operations and so forth.

This also includes moving data to and from the Stack Pointer Register and Program Counter Register.

For the primary arithmetic ALU operations like ADD, SUB, DIV and MUL, the DBUS and RBUS serve as inputs to the Arithmetic ALU like other designs with the ALU results register being R7. Other designs are focused on a separate "Accumulator". 

Current (draft) design as of September 2025. I still need to drop this onto a bread board and complete the register control logic.
![SS16-TTL-CPU](/media/REG-Signals-2025-09-09.jpg?raw=true)

## Advanced Registers

Influenced by the MIPS CPU again, my initial design has registers R0 to R7. Having eight (8) registers means having 3 bits for a source and 3 bits for a destination register format. 

The first four Registers (R0-R3) will also include an Increment/Decrement capability to increase the speed of loop counting and Rotate/Shift Operations. Since logic gates are relatively cheap, adding bitwise logical operations such as AND, OR, XOR etc will also enhance each register.

The remaining four (4) registers will not have the ALU functionalit built in but will have the ability to fetch and hold the SP and PC values via a single instruction (LDSP and LDPC).

### Register Control

Rather than have the Main Controller/Sequencer (MCS) control the registers, the MCS would signal the registers of an operation via a Register Control Bus and the Register Controller/Sequencer (RCS) does the task. This allows the Instruction fetch cycle to re-occur directly after the RCS takes over (it would do it's task(s) during the fetch, decode cycle), then be ready at the Execute cycle for the next register operation if there was one directly after the current one. 

### Localised ALU functions

Registers R0-R3 will include the ability to perform the following instructions that would typically be handled by an ALU:

* INC / DEC
* BSET / BCLR / BTST
* Shifts / Rotates
* Zero / Invert / Bitwise OR / AND / XOR operations

The flags from these operations would be pushed to a global flags register which is where the Instruction Registers would look if needed. Flags are latched at the ID stage.

The idea behind this is purely to speed up the operations by not having to access the main busses.

### Secondary Register Latch 

The first four registers have a secondary register latch ("B" Latch) to enable the basic ALU operations to be performed locally, the 2nd latch is loaded by an [XFER](/ISA/isa.md#XFER) instruction (XFER Rs, Rd) This would be different to a [LD](/ISA/isa.md#LD) instruction which moves data into the "A" Latch of a Register.

The XFER would load from the "A" of Rs into the "B" of Rd at the same time. This would then be followed by the ALU operation. Results get written to an internal latch and then back into the "A" latch.

The XFER instruction, combined with the "B" Latch is designed to speed up bitwise operations significantly as they can be done while the DBUS is freed up to get the next instruction from Code RAM.

Also see the [TRAN](/ISA/isa.md#TRAN) instruction.

## Separate Stack RAM

Why does stack RAM need to be part of main memory?

I asked myself this many times, logically a Stack is built from the top of RAM and works down as the stack grows and RAM usage grows upwards. If they meet, you are in trouble, but generally they are separate (conceptually) but share the same chips. 

If you split the stack RAM into a separate exclusive address space and have the SP register output to a "local" SP bus via some counter chips (74HC161/74HC191/74HC193), then include the control logic to manage PUSH, POP, CALL, RET and RSP (Reset SP) then you can do stack operations from registers while still having the Instruction Data Bus fetch and process more instructions, this should increase performance on stack operations. 

You can also execute stack operations independant of User RAM access as the stack uses the R-Bus while RAM is access using the D-Bus.

What you might loose is index style functions to move data intot he stack space but if PUSH/POP instructions execute fast enough then indexing is not required.

### Stack Pointer - Theory

On reset (or via the RSP Instruction) the stack is initialized to 0xFFFF, theorically you don't need to know where it resets to if it is isegregated from normal RAM.
From then on PUSH and POP operations simply present data to the SP module from Registers, it takes care of the details. 

A CALL instruction requires the current PC+1 to be pushed and a RETurn instructions requires the SP Module to present data back to PC for reloading. This has impacts on the current instruction processing so more though on CALL/RET logic might be needed to avoid out of order execution.

The SP can be considered a separate "functional Unit" and can incorporate the control logic needed to manage moving data around allowing its internal operations to run in parallel with other processing.

The design of the SP is 80% there, I need to commit my sketches to KiCad and do some block diagrams. I have also started breadboarding the SP Module.

See: [Stack_Pointer](/Stack_Pointer)

## Advanced ALU

With a number of functions integrated into the registers, the ALU can focus on Addition/Subtraction/Division and Multiplication. The details of this are still in sketch stage but there are several ways to implement this using TTL logic only. 

See: [ALU](/ALU)

## Program Counter

The inital design is for a 16-bit PC giving 64K Code memory and 64K Data memory. I have been reviewing bank switching designs and even a home built MMU design and will decided on this later. The initial block diagram above does not include the PC Add/sub logic for relative addressing, that part is still in sketch stage. I'm not happy with designs that use the 74181 chips to add to the PC, there must be a better way!
Where designs have used the ALU to implement ADD/SUB operations for the program counter, that functionality would be built into the PC module. The PC Module is basically dedicated to Instruction fetching. 

I am still working on the best way of moving data between code space and data space, for the time being the LD and MV instructions can do this as the PC and MAR are separate. I could use a move coplex instruction to move blocks of data for things like tables and strings/character data that might be needed in a program.

See: [Progam Counter](/Program_Counter)

## Implement Microcode in SRAM - (Wish List Item)

Due to the latency of EEPROMs, the use of 10ns SRAMs would increase both code execution and even instruction decoding if I use classic designs.
To implement code in SRAM, the boot process would need to backfill the SRAM on reset from an EEPROM. The result, Microcode code access goes from 50ns+ to 10ns depending on chip selection. My initial sketchs appear to be valid, but I will know when I bread board it and decided on the best way to do this on reset.

### Theory

Implemented on reset, using a special sequencer to perform SP->RD->WR->INC_SP-> repeat sequence, then when complete, switch the buffers for the EPROM to open collector and the SRAM's take effect.


# ISA

The Instruction Set Architecture (ISA) is evolving every few weeks with each revision aligning the Control Logic Decoding to the layout of the ISA. Below is the new location of the ISA documentation including a spreadsheet.

See: [Instruction set Architecture](/ISA/README.MD)

See below for a description of the key points:

![SS16-TTL-CPU](/media/2026-10-20-ISA-144645.png?raw=true)


Previous Version of the ISA is located here, https://github.com/z900collector/CPU32-Assembler/blob/main/isa.md this will be updated to point into the SS-16 project.

# Instructions

All instructions are 8 bits in length and occupy the top 8 bits of an instruction word. The lower 8 bits change depending on the instruction.

## Instruction Groups

Using an idea from the MIPS CPU, I have aimed for a fixed size instruction set. To aid both decoding and execution, the top 2 bits of all instructionas are designated as a "Type" field.

The idea behind this is to group instructions and have four separate Instruction registers. From a hardware perspective, think [74HC139](https://www.ti.com/lit/gpn/SN74HCT139) and 74HC574 Latches). This gives each of the four groups of instructions 6 bits or 64 different instructions per group.

By grouping related Instructions together, the control logic can then be implemented in logic gates for many instructions without needing EPROM style decoding. The decoding can also be passed onto the functional unit that the instructions apply too (where possible).

This allows both a parallel pipeline design where instruction fetching continues on each 2nd cycle (unless paused) and segregates the control logic needed to handle just the signals for the instructions to be handled by that pipeline. In addition, if a high group needs the busses or it's execution is likely to impact a lower group, then it can generate a STALL signal to pause execution in other pipelines. This will require a bit of experimentation to be 100% successful but that is the design goal at this stage.

So far the Identified Groups are:

* Miscellaneous Instructions (like NOP)
* Register Operations
* ALU Operations
* Call, Jump operations.

See: [ISA](/ISA)

# Software 

As I narrowed down on the width of the CPU, I decided an assembler project would highlight any issues as well as clarify the hardware needed to support the ISA. So I developed an Assembler. 
Having written 8080/8085/z80 and 68020 assembler code back in the late 70's and through the 80's as an Embedded Systems Engineer in my younger days, I decided I would borrow ideas from these CPU's as well as the MIPS and RISC-V designs.

You can find the "Soon to be Completed" Assembler here: https://github.com/z900collector/CPU32-Assembler

# Schematics, Diagrams and Simulations

I am still drawing up the schematics as I build modules. As I've taken a module approach to buidling things, I have tried to implement the circuits as KiCAD Heirarchial Sheets and I will release these in KiCad and PDF formats soon.

The majority of the design is block diagrams done in Visio and circuit simulations created in Logisim Evolution (LE) which I can highly recommend.

Most of the design has been built in LE to test logic and ideas, the IR pipelines are proving interesting to design.

As of December 2026 I have:

- Most of the ALU design done in LE and from this I can break it appart for Register ALU operation and Primary ALU operation.
- SP module designed, mostly simulated in draft stage ready for final design and then commit to a final circuit
- PC module designed, iinital simulations with adder for branching added. First KiCad draft was done but I overly complicated it. Final circuit to be started in January.
- Registers design (excluding the integration of the ALU's), register harnes simulation to show moving data between busses and dual latch design for ALU implementation.

Todo:
- User and code RAM.


Everything else is sketches on paper (lots!).

# Updates 

## Update - 2026-02-23

Currently designing the ALU and Pipeline Logic, ordered more IC's to breadboard and will start breadboarding the IR logic and first pipeline.

## Update - 2026-03-13

ISA looking fairly stable, circuit design underway in KiCAD and breadboarding commenced.

More to come!

## Update - 2026-04-14

* Uploaded XLS file and moved ISA readme into a new ISA folder. 
* Updated readme to reflect movement of instructions, some additions and some deleteions.

## Update - 2026-10-02

* KiCAD sheet design restarted, new layout style being implemented.
* Logisim design - Worked on interrupt logic and possible implementation.

## Update - 2026-12-07

* Updating content in GITHUB and building lots of simulations to test ideas.

## Contacting Me

If you need to cotact me:

sid DOT young AT gmail DOT com

Use SS-16 at the start of the Subject line (put them in square brackets) as I get a lot of emails every day and I can filter these with priority.

*Updated 2026-12-01*

