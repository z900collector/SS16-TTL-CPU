# Instructions

Draft As of 2026-12-11

## Miscelaneous Instructions

### NOP

The NOP instruction is a no operation instruction that advances the program counter by 1 and nothing else. It is typically used to delay or fill in time by using clock cycles without altering any state within the CPU.
 
The NOP instruction takes no arguments.

The format of the instruction is:

*NOP*

```
0x0000

FEDCBA98-76543210
00000000-00000000
```

### INT

The INT instruction is used to jump into the interupt table at location 0x0038 which is identical to the Z80 Mode 1 interrupt.

Provision is being made to specify the address offset similar to the 8080/8085 processor.

The INT instruction takes 1 argument (but it is ignored at this stage).

*INT x*

```
0x0100 - 0x0107

FEDCBA98-76543210
00000001-00000xxx
```

### EI

The EI instruction is used to Enable all maskable Interrupts. 

The EI instruction takes no arguments.

The format of the instruction is:

*EI*

```
0x0200

FEDCBA98-76543210
00000010-00000000
```

### DI

The DI instruction is used to Disable all maskable Interrupts. 

The DI instruction takes no arguments.

The format of the instruction is:

*DI*

```
0x0300

FEDCBA98-76543210
00000011-00000000
```

### IN

The IN instruction is used to input an 8-bit value from an I/O sub-system. It requires an 8-bit port to read from and a destination Register to write the value to.  The upper 8 bits are zero'd on write.

The iregister is specified in the upper 8 bits of the instruction and the port is specified in the lower 8-bits of the instruction.

The IN instruction takes two arguments.

*IN Port,Rd*

```
0x1000 - 0x17FF

FEDCBA98-76543210
00010ddd-PPPPPPPP

P = Port
d = Rd
```

### OUT

The OUT instruction is used to output an 8-bit value to the I/O sub-system. It requires an 8-bit port to write to and a value to write. 
The 8-bit value is obtained from the low byte of the specified source register. The port is specified in the lower 8-bits of the instruction.

The OUT instruction takes two arguments.

The format of the instruction is:

*OUT Rs, Port*

```
0x1800 - 0x1FFF

FEDCBA98-76543210
00011sss-PPPPPPPP

P = Port
s = Rs
```

## Stack Instructions

### PUSH

The PUSH instruction is used to save a value from the specified Register onto the top of the stack. The data travels via the [RBUS](/Registers/RBUS.md)

The instruction takes a "source" register referred to as "Rs". "Rs" can be R0 to R7.

The format of the instruction is:

*PUSH Rs*

```
0x2000 - 0x2070

FEDCBA98-76543210
00100000-0sss0000

s = Rs
```

### POP

The POP instruction is used to return the top value off the stack into the specified Register. The data travels via the [RBUS](/Registers/RBUS.md)

The instruction takes a destination register referred to as "Rd". "Rd" can be R0 to R7.

The format of the instruction is:

*POP Rd*

```
0x2100 - 0x2107

FEDCBA98-76543210
00100001-00000ddd

d = Rd
```

### PUSHF

The PUSHF instruction is used to save the contents of the "Flags" Register onto the top of the stack. The data travels via the [RBUS](/Registers/RBUS.md)

The instruction does not take any additional parameters

The format of the instruction is:

*PUSHF*

```
FEDCBA9876543210
001000100000oncz

o = Overflow Flag
n = Negative FLag
c = Carry Flag
z = Zero Flag
```

### POPF

The POPF instruction is used to POP the value off the stack into the Flags Register. The data travels via the [RBUS](/Registers/RBUS.md)

The format of the instruction is:

*POPF*

```
FEDCBA9876543210
001000110000oncz

o = Overflow Flag
n = Negative FLag
c = Carry Flag
z = Zero Flag
```

The instruction takes no arguments.

### RSP

The RSP instruction is used to reset the stack pointer back to 0x000. The contents of the RAM are unchanged.

The instruction has no arguments.

The format of the instruction is:

*RSP*

```
FEDCBA9876543210
0011001000000000
```

### CALL

The CALL instruction pushes the PC+2 value onto the stack and transfers control to a new location specified in the PC+1 location.
The CALL is paired with a RET instruction which POP's the return value off the stack into the PC and begins execution from that location.

The instruction takes a 16 bit absolute memory address as an argument. This value is either specified directly or it resides in one of the registers.

The format of the instruction is:

*CALL imm*

*CALL (Rs)*

### RET

The RET (return) instruction causes the top value on the stack to be retrieved and written to the PC latch, execution the continues from that location.

The instruction has no arguments.

The format of the instruction is:

*RET*

### RETI

The RETI instruction performs the same task as the RET instruction however it also clears the Interupt latch.

The instruction has no arguments.

The format of the instruction is:

*RETI*

LDSP Rd
STSP Rs

### ST

The ST instruction is used to store the contents of a Register into User RAM.

The instruction has two arguments, Rs and the address of the memory in user RAM.

The format of the instruction is:

*ST Rs,imm*


### XFER Rs,Rd

The XFER instruction is used to transfer (copy) a value from the "A" Latch of a Source Register (Rs) into the "B" Latch of a Destination Register (Rd). This instuction is only applicable where the Destination Register (Rd) is R0 to R3.

This is typically done prior to a register based ALU operation.

The instruction has two arguments, Rs and Rd.

The format of the instruction is:

*XFER Rs,Rd*


### MR

The MR instruction is used to read program memory into a Destination Register (Rd).

The instruction has two arguments, the PC location to read from and the Destination Register.

The format of the instruction is:

*MR imm,Rd*

No Flags are affected by this instruction.


### TRAN Rs

The TRAN instruction is used to transfer (copy) a value from the "A" Latch of a Register (Rs) into the "B" Latch of ithe same Register (Rd). This instuction is only applicable where the Register is R0 to R3.

This is typically done prior to a register based ALU operation.

The instruction has one argument, Rs.

The format of the instruction is:

*TRAN Rs*

No Flags are affected by this instruction.


### LD

The LD instruction is used to load a register from user RAM. Its opposite is the ST instruction to store the contents of a register into user RAM

*LD imm, Rd*

No Flags are affected by this instruction.


LDM
LDI
LDFL

CCF
CZF
SCF
SZF
COF
SOF
CSF
SSF



ADD
SUB
DIV
MUL
CMP

NOT
XOR
OR
AND

SHR
SHL
ROR
ROL
SHRC
SHLC
RORC
ROLC

DEC
INC
RRC
RLC

BSET
BCLR
BTST


STPC
LDPC

## Jumps and Branching 

Jump operation involve a 16 bit value while branches occur within 8 bit forward or back.

No Flags are altered these instructions.

### JZ

*JZ imm*


### JNZ

*JNZ imm*


### JC

*JC imm*



### JNC

*JNC imm*


### JNE

*JNE imm*


### JMP

*JMP imm*

### BRZ disp

*BRZ disp*

### BNZ

*BNZ disp*


### BRC

*BRC disp*

### BNC

*BNC disp*

### BR

*BR disp*

