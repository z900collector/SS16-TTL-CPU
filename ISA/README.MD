# SS-16 Instruction Set Architecture #

STATUS: Incomplete! As I build each functional unit I am adding and updating this page.

# Overview

Currently I am building a 16 bit version of the TTL based CPU, so the instruction word is fixed at 16 bits. This has been influenced by various RISC CPU designs. Eventually I will move to a 32-Bit design once I have actually built a working system.

The design of the ISA has undergone many evolutions as I process through the final details and create Logisim Circuits testing the design.

## Instruction Format

The 16-Bit ISA uses the top 2 bits (15,14) to define the instruction "type" for the four parallel instruction registers. This leaves 6 bits for the Instruction followed by the lower 8 bits being used for Source and Destination register definitions (3 bits each for 8 Registers) or in the case of I/O operations using IN/OUT, the 8 bits identifies the port.

For Instructions that do not use registers, the S & D bits are basically 0 unless they are used for an 8-bit immediate value.

In a 16 bit design, the bit assignements are currently defined as:

```
FEDCBA98 76543210
TTiiiiii -SSS-DDD
```

Where:

 "TT" is a Type bit.
 "iiiiii" is an Instruction.
 "SSS" is a Source Register
 "DDD" is a Destination Register.
 "-" Not defined (zero)

## Instruction Mapping

The table below is the current mapping of instructions as of 26 November 2026:

![Instruction Mapping Table](media/2026-11-24-ISA-151606.png?raw=true)

Note: If there are 16 registers then the format for Rs & Rd is SSSS DDDD

The full list of instructions so far required is documented in a spreadsheet that you can find here. The spreadsheet is a living document that gets updated frequently:

[Current ISA spreadsheet](/ISA/ISA-2026-11-23.xls) 

## Instruction Format Breakdown

### Type Bits 

The "Type Bits" denoted throughout this project represent the top two bits of the Instruction word and are reffered to as "T" bits. They allow grouping instructions that are common or need the same metadata and are designated as follows:
```
00------ I/O, Interrupt and Misc Instructions.
01------ Register Moves involving memory/Immediate values and ALU.
10------ Transfer Register and Register specific ALU Operations.
11------ Jump/Call Instructions + (HALT -> all F's).
```


## Instruction mnemonic bit encoding

Bits 13-8 are allocated for instructions.

Below is the 8 bit value representing the upper 8 bits of an instruction:

```
FEDC BA98
00-- ---- Type 0 Instruction - Miscellaneous/ALU 00-4f
01-- ---- Type 1 Instruction - Moves to/from memory 50-7f
10-- ---- Type 2 Instruction - Register operations 80-bf
11-- ---- Type 3 Instruction - Jumps/Calls (+halt) c0-ff
--II IIII Instruction
```

The "Type" bits also form the instruction but are used to break the ISA into four groups that is directly tied to decoding logic. The decoding logic is split between 4 instruction pipelines. 

Each instruction group share similar CPU functionality, this is done to make the decoding easier and faster as well as provide additonal information to a common group of instructions.

For example, Type 0 instructions do not reference the PC value, while Type 3 instructions do, so the decoding logic for IN,OUT,DI,EI is much simpler that a JZN instruction. Since type 0 instructions do not effect the flags they can execute quickly while other instructions are being decoded and will not influence them.

Using four separate Instuction decoding queues should allow different methods of instruction decoding, such as decoding on a functional unit rather than centralising the control signal generation and using lots of decoding EPROMs

**This is still in design phase so this can/will change over time.**

Notes: SP always points to the last value written. I.e PUSH or return address.

### Type 0 Instructions

The type 0 instructions have a range of 0x00-0x3F
```
	NOP                ; No Operation Instruction
	INT <I>            ; Jump to Interupt Routine I (0x00 to 0xFF)
	EI                 ; Enable Interupts - Making Instruction available but no interupts in design yet
	DI                 ; Disable Interupts

	IN <p>,Rd          ; Input from Port <p> where p=0x00 to 0xFF (Lower 8 bits of Instruction).
	OUT <p>,Rs         ; Output to Port <p> from Rs

	PUSH <Rs>          ; Dec SP and then PUSH the Register Rn onto the stack
	POP <Rd>           ; POP stack into Register Rn and Inc SP.
	PUSHF              ; Dec SP and then PUSH the Flags Register onto the stack
	POPF               ; POP stack into Flags Register and Inc SP.

	LDSP Rd            ; Load SP into Rd
	STSP Rs            ; Load SP from Rs
	RSP                ; Reset Stack Pointer
```

### Type 1 Instructions

Type 1 Instructions have a range of 0x40-0x7F

```
	ST  RD,#1234       ; store Register into memory location 0x1234 (16 bits)
	XFER Rd, Rs        ; Load the Value from Rs into the "B" latch of Rd (Rd is R0-R3 only)
	MOV (M), Rd        ; Load Rd with value from Code Space
	LD  Rd,Rs          ; Load Rd with the value from Rs
	LD  Rd,0x52        ; Load Rd with the Immediate (8 bits)value stored in the instruction (single fetch)
	LDM Rd,(M)         ; Load Rd with the value stored in memeory location M
	LDI Rd,#1234       ; Load Rd with the 16bit word 0x1234 stored in PC+1
	LDI Rd,0x52        ; Load Rd with the Immediate (8 bits)value stored in the instruction (single fetch)
	LDFL Rd            ; Load Flag register into Rd

	CCF                ; Clear Carry Flag
	CZF                ; Clear Zero Flag
	SCF                ; Set Carry Flag
	SZF                ; Set Zero Flag
	COF                ; Clear Overflow Flag
	SOF                ; Set Overflow Flag
	CSF                ; Clear Sign Flag
	SSF                ; Set Sign Flag

	ADD Rs1,Rs2        ; ADD value in Rs1 and Rs2 and write back to results register with C/Z flags set.
	SUB Rs1,Rs2        ; Subtract Rs1 from Rs2
	DIV Rs1,Rs2        ; Divide Rs1 with Rs2
	MUL Rs1,Rs2        ; Multiple Rs1 with Rs2
	CMP Rs1,Rs2        ; Compare Rs1 with Rs2
```

### Type 2 Instructions ###

Type 2 Instructions are for Register operations and have a range of 0x80-0xBF

```
	NOT Rn             ; bitwise NOT Register Latch A with Latch B set/clear "Z" Flag 
	XOR Rn             ; bitwise XOR Register Latch A with Latch B set/clear "Z" Flag 
	OR  Rn             ; bitwise OR Register Latch A with Latch B set/clear "Z" Flag
	AND Rn             ; bitwise AND Register Latch A with Latch B set/clear "Z" Flag


	DEC Rn             ; Decrement Register "Rn" set/clear "C/Z" Flags
	INC Rn             ; Increment Register "Rn" set/clear "C/Z" Flags
	RRC Rn             ; Rotate Register Right through Carry
	RLC Rn             ; Rotate Register Left through Carry

	SHR Rn             ; Shift Register Right, no carry bit affected
	SHL Rn             ; Shift Register Left, no carry used
	ROR Rn             ; Rotate Register Right without carry
	ROL Rn             ; Rotate Register Left without carry
	SHRC Rn            ; Shift Register Right, Bit-0 into carry and Bit-15 position Through Carry
	SHLC Rn            ; Shift Register Left, Bit-15 into Carry, 0 into Bit-0
	ROLC Rn            ; Rotate Register Left, Bit-15 into Carry, Carry into Bit-0
	RORC Rn            ; Rotate Register Right, Bit-0 into Carry and Bit-15

	BSET Rn, B         ; Set bit "B" in Register "Rn"
	BCLR Rn, B         ; Clear (set to zero) bit "B" in Register "Rn"
	BTST Rn, B         ; Test bit "B" in Register "Rn" and set/clear "Z" Flag
```

### Type 3 Instruction ###

Type 3 Instructions are primarily for Jumps/Calls/Returns (+ HALT) 0xC0-0xFF

Branches only have an 8 bit displacement while jumps provide a 16 bit address to jump to in the word following the instruction.

```
	JZ  label         ; Jump if Z Flag is set (Z=1)
	JNZ label         ; Jump if Z Flag is clear (Z=0)
	JC  label         ; Jump if Carry is set (C=1)
	JNC label         ; Jump if Carry is NOT set (C=0)
	JNE Rs,Rd,M       ; jump if Rs = Rd to M
	JMP M             ; Jump to location M in ROM
	BRZ <d>           ; Branch using the 8-bit displacement
	BNZ <d>           ; Branch if not Zero using the 8-bit displacement
	BRC <d>           ; Branch if carry set using the 8-bit displacement
	BNC <d>           ; Branch if carry not set using the 8-bit displacement
	BR <d>            ; Branch using the 8-bit displacement

	LDPC              ; Load Stack Pointer to Rd
	STPC              ; Store Rs to the Stack Pointer

	CALL label        ; Call code at location defined by "label", SP=SP+1, return address pushed to SP
	CALL (Rs)         ; Call code at location held in Register Rs
	RET               ; Return to location on SP and SP=SP-1
	RETI              ; Return from Interrupt

	HALT              ; Turn off system clock (Basically stop with PC set to location of HALT
```

## Registers

The current design has 8 [registers](/Registers/README.md) called R0 to R7.

Having 8 registers allows for a 3-bit addressing scheme within an instruction. When specifiying both Source and Destination registers that are 3 bits each, only 6 bits are needed within the lower byte of the instruction.
This leaves 2 bits for future use, such as expanding to 16 registers.

It should be noted that the [IN](/ISA/isa.md#IN) & [OUT](/ISA/isa.md#OUT) instructions use bits 8-10 of the instruction word for the register and the lower 8 bits are the I/O Port.

- R0-R3 are specialized registers with extended ALU capability (INC/DEC/SHL/ROL etc).
- R7 is slated as the results register for ALU maths operations.
- R6 can be loaded with the Program Counter (PC) value using the LDPC instruction.
- R5 was initially defined to hold the Stack Point (SP) value using the LDSP instruction however as the SP Module is a closed functional unit there is little point in returning the SP value.

## Instruction Mapping Table

![ISA Table](media/2026-11-24-ISA-Table-151753.png?raw=true)

**Updated 2026-12-18**

